# YouTube Conhecimento — Base de Conhecimento Operacional

Referência densa para a skill youtube-videos. Organizada por área de aplicação.

---

## 1. ALGORITMO DO YOUTUBE (2024-2025)

### Como Funciona (Pipeline de 2 Estágios)

**Estágio 1 — Candidate Generation:** Seleciona centenas de vídeos potenciais do inventário.
**Estágio 2 — Ranking:** Ordena candidatos por probabilidade de satisfação do viewer específico.

**3 Grupos de Sinais (peso estimado):**

| Grupo | Peso | Sinais |
|-------|------|--------|
| Satisfação | ~35% | Pesquisas pós-vídeo, sentimento dos comentários, retorno ao canal em 7-30 dias, não usar "não recomendar" |
| Engajamento | ~30% | Watch time, AVD, session time, likes, comments, shares |
| Click | ~20% | CTR (click-through rate), impressões convertidas |
| Outros | ~15% | Frequência, topical authority, freshness, diversidade |

**Conceito "Pull vs Push":** O algoritmo NÃO empurra seus vídeos. Ele PUXA vídeos do inventário para satisfazer cada viewer. A Home Page funciona como concierge: "O que fará este usuário feliz agora?". Implicação: posicione o vídeo como a MELHOR resposta para uma necessidade específica.

### Fontes de Tráfego

| Fonte | Como Funciona | Otimização |
|-------|--------------|------------|
| **Browse/Home** | Recomendação personalizada na Home | Thumb forte + satisfação alta + topical authority |
| **Suggested** | Sidebar "próximo vídeo" | Conexão temática com ecossistema, playlists, séries |
| **Search** | Busca ativa por keywords | SEO no título/descrição + AVD alto |
| **Subscriptions** | Feed de inscritos | Consistência + notificações ativas |

**Proporção saudável para educacional:** 40-50% Browse + 25-35% Suggested + 15-25% Search.

### Funil de Teste do Algoritmo

```
PUBLICAÇÃO
  → Fase 1: Teste com audiência quente (inscritos, recentes) — 24-48h
  → Fase 2: Expansão moderada (viewers similares) — se CTR+AVD bons
  → Fase 3: Escala ou Estagnação — baseado em satisfação
  → Fase 4: Cauda longa (evergreen via Search/Suggested) — meses/anos
```

### Topical Authority (Autoridade Tópica)

O algoritmo associa canais a clusters de tópicos. Quanto mais vídeos profundos em um cluster específico:
- Mais impressões para novos vídeos nesse cluster
- Mais aparições em Suggested de vídeos similares
- Mais confiança do algoritmo para expandir audiência

**Como construir:** Mínimo 5-10 vídeos profundos no mesmo sub-nicho antes de expandir. Verticalidade > Horizontalidade.

### Mitos vs. Realidade

| Mito | Realidade |
|------|-----------|
| "Horário de postagem é crucial" | Impacto marginal. Audiência quente vê nas primeiras horas independente. Checar "When your viewers are on YouTube" no Analytics |
| "Hashtags fazem grande diferença" | Impacto mínimo. 3-5 relevantes, mas não muda o jogo |
| "Vídeo longo sempre performa melhor" | FALSO. Vídeo longo com baixa retenção é pior que curto com alta retenção. Duração ideal = quanto tempo o tema PRECISA |
| "YouTube penaliza quem muda de assunto" | Não penaliza, mas topical authority reseta no novo assunto |
| "Tags são essenciais para SEO" | Peso pequeno. Servem mais para variações de escrita/spelling |

---

## 2. THUMBNAILS — A CIÊNCIA DO CLICK

### Princípios Fundamentais

1. **1 Ideia Visual** — Thumb comunica UMA coisa em 200-500ms (tempo de decisão do viewer)
2. **Contraste forte** — Funcionar em tamanho pequeno (mobile = maioria dos views)
3. **2-4 palavras máximo** de texto (se houver)
4. **Rostos com emoção** — Expressão exagerada aumenta CTR (exceto se o canal tem brand visual diferente)
5. **Curiosity gap visual** — Mostrar "antes" sem o "depois", ou elemento misterioso

### Regra do Casamento Thumb × Título

```
THUMB MOSTRA → drama, emoção, elemento visual, o "quê"
TÍTULO EXPLICA → contexto, promessa, o "por quê" clicar

NUNCA: thumb e título dizendo a mesma coisa
SEMPRE: um complementa o outro para criar curiosity gap completo
```

### Padrões dos Maiores Canais

| Canal | Padrão | Aplicação B2B |
|-------|--------|---------------|
| MrBeast | Emoção extrema + elemento único + cores vibrantes | Adaptar emoção para "surpresa intelectual" |
| Ali Abdaal | Elementos de produtividade + texto curto + paleta consistente | Direto — funciona para educacional |
| Veritasium | Conceito visual intrigante + mínimo texto | Bom para "myth-buster" e conteúdo conceitual |
| MKBHD | Produto hero + paleta consistente + marca forte | Bom para reviews/análises |

### CTR Benchmarks

| CTR | Classificação | Ação |
|-----|--------------|------|
| <3% | Ruim | Thumb/título precisam de reformulação urgente |
| 3-4.5% | Abaixo da média | Testar nova thumb (A/B test nativo) |
| 4.5-6% | Médio (ok para educacional) | Funcional, otimizar incrementalmente |
| 7-8% | Bom | Performando bem |
| 9-10%+ | Excelente | Packaging está otimizado |

**Atenção:** CTR varia por fonte. Home/Browse tem CTR mais baixo (mais impressões frias) vs. Search (mais alto, viewer com intenção).

### Processo de Criação de Thumbnail

```
1. ANTES DE GRAVAR: definir 2-3 conceitos de thumbnail
2. Mockup rápido → teste de legibilidade em tamanho pequeno
3. Gravar com thumb em mente (captar expressões, cenários)
4. Versão final → A/B test se possível
5. Se CTR < benchmark após 48h → testar nova versão
```

### Anti-Padrões de Thumbnail

- ❌ Muito texto (>4 palavras)
- ❌ Elementos pequenos invisíveis no mobile
- ❌ Repetir informação do título
- ❌ Visual genérico sem elemento diferenciador
- ❌ Clickbait visual que não condiz com conteúdo (mata satisfação)
- ❌ Inconsistência visual entre vídeos (dificulta reconhecimento)

---

## 3. TÍTULOS — A PROMESSA IRRESISTÍVEL

### Padrões que Funcionam para Educacional

| Padrão | Exemplo | Quando Usar |
|--------|---------|------------|
| How-to Transformação | "Como Criar Funis que Convertem +30% (Passo a Passo)" | Search-first, tutorial |
| Contraste/Counter-intuitive | "Por Que Reduzir Preço DESTRÓI Suas Vendas" | Browse, autoridade |
| Autoridade Explícita | "O Framework de $100M que Empresas SaaS Usam para Reter Clientes" | Thought leadership |
| Experimento Temporal | "Testei [X] por 30 Dias. Os Resultados Me Surpreenderam." | Discovery, viral |
| Lista Hiper-Específica | "7 Métricas que Todo CMO Deveria Monitorar Diariamente" | Search + Browse |
| Revelação/Bastidores | "Como [Empresa] Cresceu 400% em 6 Meses (O Que Ninguém Conta)" | Curiosity gap forte |

### Estrutura do Título

```
[OBJETO CONCRETO] + [RESULTADO/DOR] + [CONTEXTO DE AUTORIDADE opcional]

Exemplos:
"O Script de Vendas que Fechou R$2M em 90 Dias"
"5 Erros de Marketing que Estão Queimando Seu Budget"
"Google Analytics 4: Setup Completo em 15 Minutos (2025)"
```

### SEO vs. CTR no Título

| Foco | Quando | Como |
|------|--------|------|
| SEO-first | Vídeo Search (tutorial, how-to) | Keyword principal no início: "Google Ads: Como Criar Campanha..." |
| CTR-first | Vídeo Browse/Home | Benefício + curiosidade: "O Erro que 90% dos Marketeiros Cometem" |
| Híbrido | Evergreen com potencial viral | Keyword + hook: "Email Marketing: A Sequência de 5 Emails que Gera R$50k/mês" |

### Power Words que Aumentam CTR

**Números:** específicos > genéricos ("R$47.000" > "muito dinheiro")
**Verbos de ganho/perda:** "destruir", "escalar", "dominar", "eliminar"
**Bastidores:** "o que ninguém conta", "por dentro", "a verdade sobre"
**Temporais:** "em X dias", "2025", "agora"

### Processo de Geração de Títulos

```
1. Gerar 10-20 opções rápidas
2. Filtrar para 6: 3 seguras + 3 ousadas
3. Testar com 2-3 pessoas (informal)
4. Escolher 1 principal + 1 backup
5. Se CTR baixo após 48-72h → trocar para backup
```

### Título × Retenção

A promessa do título DEVE ser paga nos primeiros 30-60 segundos. Se o título promete "o framework de $100M", o framework deve aparecer rápido. Promessa não cumprida = drop de retenção + penalidade de satisfação.

---

## 4. ROTEIRO E ESTRUTURA — ENGENHARIA DE RETENÇÃO

### 7 Frameworks de Roteiro

#### 1. Problema-Causa-Plano-Execução-Next (Tutorial Estratégico)
```
ABERTURA: "Você tem [problema]? A causa real é [X]. Hoje vou te dar o plano completo."
CORPO: Causa profunda → Plano em 3-5 passos → Execução detalhada de cada passo
FECHAMENTO: Recap + "O próximo passo é [ação]" + Teaser do próximo vídeo
Ideal para: 10-15min, Search-first, evergreen
```

#### 2. Veritasium (Conflito Cognitivo)
```
ABERTURA: Validar crença comum (incorreta) → Apresentar dado contraditório
CORPO: Investigação — hipóteses → dados → revelação
FECHAMENTO: Nova verdade + implicações + "o que muda na prática"
Ideal para: 12-20min, Browse, thought leadership, myth-buster
```

#### 3. Ali Abdaal Deep List
```
ABERTURA: "Após [experiência], identifiquei [N] [coisas]. A #[X] mudou tudo."
CORPO: 5-7 itens, cada com: mini-história + framework + takeaway acionável
FECHAMENTO: "Se tivesse que escolher só 1, seria [X] porque..."
Ideal para: 10-18min, Browse+Search, conteúdo denso
```

#### 4. Cinematic Case Study
```
ABERTURA: Protagonista → dor → tentativas falhas
CORPO: Descoberta → execução → obstáculos → resultados
FECHAMENTO: Lições universais → como aplicar
Ideal para: 12-20min, storytelling forte, case de cliente
```

#### 5. MrBeast Adapted (Re-engagement)
```
ABERTURA: Promessa forte + visual impactante nos primeiros 5s
CORPO: Re-engagement a cada 20-40s (visual, pergunta, revelação, mudança)
FECHAMENTO: Clímax escalado + setup para próximo vídeo
Ideal para: 8-15min, Discovery/Browse, conteúdo com elementos visuais
```

#### 6. Nerdwriter Essay
```
ABERTURA: Cold open com cena/dado impactante → tese
CORPO: 3 atos (contexto → análise → síntese) com evidências e reflexões
FECHAMENTO: Conclusão acionável que conecta à vida do viewer
Ideal para: 10-15min, conteúdo mais reflexivo/ensaístico
```

#### 7. Workshop Prático
```
ABERTURA: "Ao final deste vídeo, você vai ter [resultado concreto]. Abra [ferramenta]."
CORPO: Passo real → execução na tela → resultado parcial → próximo passo
FECHAMENTO: Recap do que construíram juntos + desafio
Ideal para: 15-25min, tutorial hands-on, Search-first
```

### Primeiros 30 Segundos — Engenharia do Hook

```
[0:00-0:05] HOOK: Promessa + stakes ("Esse framework gerou R$2M...")
[0:05-0:15] CONTEXTO + CREDIBILIDADE: Quem você é para falar disso (visual: dashboards, resultados)
[0:15-0:30] ROADMAP + OPEN LOOP: "Vou te mostrar os 3 passos. O segundo é o que 90% erra."
```

**Meta:** Reter 65-70%+ após primeiro minuto. Se cai abaixo de 60%, hook precisa ser refeito.

**Técnica "Qualificação Negativa":** "Se você procura hack rápido, fecha esse vídeo. Isso é sobre infraestrutura." → Aumenta autoridade e retenção do público certo.

### Técnicas de Retenção (Micro)

| Técnica | O Que É | Frequência |
|---------|---------|-----------|
| Open loops | Prometer algo que será revelado mais à frente | 1 por bloco |
| Nested loops | Abrir loop dentro de loop | 2-3 por vídeo |
| Pattern interrupt | Mudança visual: câmera, B-roll, gráfico, zoom | A cada 20-40s |
| Bucket brigades | "Mas aqui é onde fica interessante..." "E tem mais..." | Transições entre blocos |
| Perguntas diretas | "Você já passou por isso?" (mesmo retórica) | 2-3 por vídeo |
| Re-engagement | Mini-revelação ou dado surpreendente | A cada 2-3 min |
| Subconscious loops | Frase incompleta antes do corte | Em transições |

### Técnicas de Retenção (Macro)

- **Blocos de 2-4 min:** Cada bloco = sub-problema completo com mini-resolução
- **Curva de energia:** Alternar blocos densos com momentos mais leves (story, analogia)
- **Regra dos 30% (Ali Abdaal):** O melhor insight deve vir entre 30-40% do vídeo, não no final
- **Pacing variável:** Aceleração para dados/fatos, desaceleração para stories/reflexão
- **8-10 cortes/min** é referência para talking head de alta retenção

### Curva de Retenção — Diagnóstico

| Padrão da Curva | Diagnóstico | Ação |
|-----------------|-------------|------|
| Drop vertical após intro (>35% nos primeiros 30s) | Hook fraco ou promessa não paga | Refazer abertura |
| Queda gradual constante | Baixa densidade de valor | Cortar enrolação, mais insights/min |
| Dips pontuais em momentos específicos | Momento chato/confuso identificável | Cortar ou reestruturar o trecho |
| Plateau estável com queda no final | Saudável | Normal — CTA antes da queda |
| Spikes de retenção >100% (relativa) | Viewer rebobinando = conteúdo valioso | Criar mais conteúdo desse tipo |

### Fechamento sem Matar Retenção

- **NUNCA** diga "é isso" ou "encerrando" antes do CTA
- CTA de like/inscrição = mid-video (5-10s após grande insight)
- CTA final = próximo vídeo ("Se você curtiu isso, vai amar [próximo tema]")
- End screen com 2 vídeos: 1 avançado + 1 básico

---

## 5. PRODUÇÃO — O QUE IMPACTA PERFORMANCE

### Edição para Retenção

- Remover TODO dead air (pausas, "ums", respirações longas)
- B-roll funcional: ILUSTRA o que está sendo dito (não decorativo)
- Pattern interrupts visuais a cada 20-40s: zoom, ângulo, gráfico, texto
- Texto na tela: curto, não repete fala verbatim, posição consistente
- Música de fundo: sutil, sem letras, volume 10-15% da voz

### Áudio = Não Negociável

Para B2B/educacional, áudio ruim = percebido como menos credível. Investir em microfone > câmera.
- Padrão mínimo: 48kHz, 384kbps
- Tratamento acústico básico > microfone caro em sala com eco
- Sem ruídos de fundo perceptíveis

### Visual

- Iluminação > Câmera (ring light ou softbox > webcam no escuro)
- Background organizado com 2-3 elementos de contexto (livros, quadro, planta)
- Enquadramento consistente entre vídeos (reconhecimento visual)

### Duração Ideal

| Tipo de Conteúdo | Duração Recomendada |
|-----------------|-------------------|
| Tutorial/How-to simples | 7-10 min |
| Tutorial profundo/hands-on | 12-20 min |
| Case study/análise | 10-18 min |
| Thought leadership/essay | 10-15 min |
| Workshop completo | 15-25 min (com chapters) |

**Regra:** Se a retenção cai abaixo de 40% antes da metade → vídeo está longo demais para o valor entregue.

---

## 6. SEO E DESCOBERTA

### Hierarquia de Importância SEO

| Elemento | Importância | Como Otimizar |
|----------|------------|--------------|
| Título | ⭐⭐⭐⭐⭐ | 1-2 keywords naturalmente nos primeiros 50 chars |
| Transcrição/áudio | ⭐⭐⭐⭐ | YouTube lê áudio — diga as keywords no vídeo |
| Descrição (primeiros 150 chars) | ⭐⭐⭐⭐ | Keyword + benefício na primeira frase |
| Chapters (títulos) | ⭐⭐⭐ | Keywords nos nomes dos capítulos |
| Tags | ⭐⭐ | 5-15 relevantes, variações de spelling |
| Hashtags | ⭐ | 3-5 no máximo (impacto mínimo) |

### Estrutura da Descrição

```
[Linha 1-2]: Keyword + benefício + gancho (visível sem expandir)
[Linha 3-5]: Contexto e promessa do vídeo
[CHAPTERS com timestamps]
[Links internos: outros vídeos relacionados]
[Links externos: recursos mencionados]
[Call to action: inscreva-se, comunidade, etc.]
```

### Otimização por Fonte de Tráfego

| Fonte | Estratégia |
|-------|-----------|
| Search | Título keyword-first, descrição reescreve a pergunta com sinônimos |
| Browse | Título benefício+curiosidade, thumb emocional/intrigante |
| Suggested | Conexão visual/temática com ecossistema, playlists, séries |

### Playlists e Session Time

- Session time = tempo total que o viewer fica no YouTube → fator importante de ranking
- Playlists com títulos descritivos (keywords) → aparecem em Search
- Sempre ter 2 vídeos de end screen: 1 avançado + 1 básico
- Séries numeradas ou temáticas criam consumo sequencial

---

## 7. CRESCIMENTO DE CANAL — FASES

### Fase 1: 0 → 1.000 inscritos (30-90 dias)

```
ESTRATÉGIA: Nicho hiper-claro + ASQ Method (Answer Specific Questions)
CONTEÚDO: 10-20 vídeos respondendo perguntas específicas do avatar
FOCO: Search-first (keywords com demanda, baixa competição)
FREQUÊNCIA: 1-2 vídeos/semana
PACKAGING: Investir em thumb+título desde o vídeo 1
MÉTRICA DE SUCESSO: CTR >4% + AVD >50% = sinais positivos
```

### Fase 2: 1.000 → 10.000 (Valley of Death)

```
ESTRATÉGIA: Dobrar no que funcionou + upgrade de packaging
CONTEÚDO: Reembalar evergreen que performou + tentpole videos maiores
FOCO: Search → Browse (expandir para Home/Suggested)
FREQUÊNCIA: 1-2/semana com qualidade crescente
CROSS-PLATFORM: LinkedIn + Instagram direcionando para YouTube
MÉTRICA: Proporção Browse crescendo vs. Search
```

### Fase 3: 10.000 → 100.000+

```
ESTRATÉGIA: Clareza em 1-3 formatos vencedores + serialização
CONTEÚDO: Franquias ("Analisando Canais #01, #02..."), séries temáticas
FOCO: Browse + Suggested dominando (>60% do tráfego)
PRODUÇÃO: Upgrade incremental (não radical)
COLABS: Colaborações cirúrgicas com canais complementares
MÉTRICA: Watch time total crescente mês a mês
```

### Content Strategy: Hero/Hub/Help

| Tipo | % do Canal | Objetivo |
|------|-----------|----------|
| Help (Evergreen) | 60-70% | Responder perguntas, SEO, cauda longa |
| Hub (Séries) | 20-30% | Fidelizar audiência, session time |
| Hero (Big Bets) | 10% | Viralizar, atrair nova audiência |

### Erros Fatais de Crescimento

1. Julgar o canal antes de 50-100 vídeos
2. Sem estratégia clara por vídeo (qual fonte de tráfego? qual objetivo?)
3. Títulos e thumbnails genéricos
4. Misturar nichos sem conexão (mata topical authority)
5. Não analisar o que funciona (ignorar Analytics)
6. Priorizar frequência sobre qualidade
7. Copiar entretenimento em canal educacional

### Monetização (Benchmarks)

| Métrica | Geral YouTube | Educacional | B2B/Business |
|---------|--------------|-------------|-------------|
| CPM | $1-5 | $10-25 | $15-50 |
| RPM | $1.25-2.50 | $2.75-6.88 | $7-50 |
| Requirement | 1K subs + 4K watch hours (12 meses) OU 10M Shorts views (90 dias) | | |

**Além de AdSense:** Sponsorships (3-10x mais que ads), cursos/mentorias (maior alavanca), consulting, membership.

---

## 8. ANALYTICS — INTERPRETAR E AGIR

### Hierarquia de Métricas

**Nível Vídeo:** Impressões → CTR → Views → Watch time → AVD → Retenção (absoluta e relativa)
**Nível Canal:** Watch time total → Browse/Suggested vs Search ratio → Retenção vs canais similares

### Funil de Impressões — Diagnóstico

| Cenário | Diagnóstico | Ação |
|---------|------------|------|
| Baixas impressões + CTR/AVD bons | Algoritmo ainda não confia | SEO + cross-platform + paciência |
| Altas impressões + CTR baixo | Packaging ruim | Nova thumb + novo título |
| Boas impressões + CTR bom + AVD baixo | Retenção ruim | Melhorar roteiro/edição |
| Tudo bom | Vídeo saudável | Criar sequência/série nesse tema |

### Quando YouTube "Mata" um Vídeo

**Sinais:** Impressões caem para ~0 após pico inicial de 48-72h.
**Ações possíveis:**
1. Nova thumbnail + título (A/B test)
2. Adicionar a playlists estratégicas
3. Links internos de vídeos com mais tráfego
4. Aceitar como "long tail" se o tema é evergreen
5. NÃO deletar — pode reviver meses depois via Search

### Retention Benchmarks

| AVD / Duração | Classificação |
|--------------|---------------|
| 50-60%+ | Muito bom (8-15min) |
| 40-50% | Médio |
| 30-40% | Abaixo da média |
| <30% | Problemático |
| 70%+ primeiro minuto | Alto potencial de escala |

---

## 9. MESTRES DE REFERÊNCIA

### Globais

| Canal | Especialidade | Técnica-chave para Estudar |
|-------|--------------|--------------------------|
| Ali Abdaal | Produtividade | Regra dos 30%, estrutura modular, consistency |
| Veritasium | Ciência/Educação | Conflito cognitivo, mystery → reveal |
| Mark Rober | Engenharia/Storytelling | Narrativa cinematográfica, produção épica |
| MKBHD | Tech/Reviews | Brand consistency, visual identity |
| Paddy Galloway | YouTube Strategy | Data-driven growth, análise de canais |
| Film Booth | Storytelling/Retenção | Técnicas de retenção, edição para engagement |
| Think Media / Sean Cannell | Creator entrepreneurs | SEO, thumbnails, monetização |

### Brasil

| Canal | Especialidade | Técnica-chave |
|-------|--------------|--------------|
| Ícaro de Carvalho | Narrativa/Marketing | Conflito narrativo, polarização, brand voice |
| Pedro Sobral | Tráfego Pago | Overdelivery, lives semanais, escassez |
| Joel Jota | Alta Performance | Repetição estratégica, networking como conteúdo |
| Primo Rico | Finanças | Linguagem acessível, volume, consistência |
| Hyser | Marketing/Design | Criatividade visual, tutoriais práticos |

### Recursos de Estudo

- **Livros:** "YouTube Secrets" (Sean Cannell), "The YouTube Formula" (Derral Eves)
- **Cursos:** Part-Time YouTuber Academy (Ali Abdaal), Film Booth courses
- **Newsletters:** Creator Science (Jay Clouse), Publish Press (Colin & Samir)
- **Ferramentas:** vidIQ, TubeBuddy (SEO e analytics), Canva/Photoshop (thumbnails)

---

## 10. SPECS TÉCNICAS

### Upload de Vídeo

| Spec | Recomendação |
|------|-------------|
| Container | MP4 |
| Codec | H.264 (compatível) ou H.265/VP9/AV1 |
| Resolução | 4K recomendado (garante codec VP9/AV1 = melhor qualidade) |
| Bitrate 1080p/30fps | 8 Mbps |
| Bitrate 4K/30fps | 35-45 Mbps |
| Bitrate 4K/60fps | 53-68 Mbps |
| Áudio | AAC-LC, 48 kHz, stereo |
| Limite | 256 GB max, 12h max duração |

### Thumbnail

| Spec | Valor |
|------|-------|
| Tamanho | 1280×720 px (mín 640px largura) |
| Aspect ratio | 16:9 |
| Formatos | JPG, PNG, GIF, BMP |
| Tamanho arquivo | Até 2 MB |

### Limites de Texto

| Campo | Limite |
|-------|--------|
| Título | 100 chars (trunca ~70 em feeds) |
| Descrição | 5.000 chars |
| Tags | 500 chars total |
| Hashtags | 15 max (acima = todas ignoradas) |

### Horários de Upload (Referência)

- **Global:** 12-15h e 18-21h dias úteis
- **Brasil:** 15-18h BRT (pico típico)
- **Melhor prática:** Checar "When your viewers are on YouTube" no Analytics

---

## CHECKLISTS OPERACIONAIS

### Pré-Produção
```
[ ] Avatar específico definido
[ ] Tema validado (demanda real + YouTube Search)
[ ] 10-20 títulos gerados → 2-3 fortes selecionados
[ ] 2-3 conceitos de thumbnail mockados
[ ] Casamento thumb×título verificado
[ ] Objetivo do vídeo definido (Search/Browse/Suggested)
```

### Roteiro
```
[ ] Framework escolhido (adequado ao objetivo)
[ ] Hook scriptado (30-60s detalhado)
[ ] Blocos de 2-4 min com transições (open loops)
[ ] Marcações visuais (B-roll, gráficos, texto)
[ ] CTA posicionado mid-video (após melhor insight)
[ ] Fechamento com ponte para próximo vídeo
```

### Produção
```
[ ] Áudio checado (qualidade, sem ruídos)
[ ] Iluminação adequada
[ ] Enquadramento consistente
[ ] B-roll específico coletado
```

### Edição
```
[ ] Dead air removido
[ ] B-roll funcional inserido (ilustra, não decora)
[ ] Pattern interrupts a cada 20-40s
[ ] Áudio mixado (voz clara, música sutil)
[ ] Texto na tela: curto, não repete fala
```

### Publicação
```
[ ] Título: keyword + promessa forte (≤70 chars visíveis)
[ ] Thumbnail: clara, casada com título
[ ] Descrição: keyword nos primeiros 150 chars + chapters + links
[ ] Tags: 5-15 relevantes
[ ] Hashtags: 3-5
[ ] End screens: 2 vídeos (1 avançado + 1 básico)
[ ] Playlist: adicionado a playlist relevante
```

### Pós-Publicação (48-72h)
```
[ ] CTR vs. benchmark do canal
[ ] AVD vs. vídeos similares
[ ] Curva de retenção: hook, dips, spikes
[ ] Se CTR baixo + retenção boa → testar nova thumb/título
[ ] Se retenção baixa → anotar aprendizado para próximo roteiro
```
