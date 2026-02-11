# Pesquisa Consolidada — Repurposing de Conteúdo Longo

Fonte: 3 relatórios de pesquisa sobre IA para scoring, estratégias de repurposing e identificação de momentos magnéticos.

---

## 1. TAXONOMIA DE MOMENTOS MAGNÉTICOS

Todo conteúdo longo contém 6 tipos de momentos de alto valor. O sistema deve classificar cada trecho em uma ou mais categorias:

### Tabela de Tipos

| Tipo | Definição | Marcadores Linguísticos | Resultado Esperado |
|------|-----------|------------------------|--------------------|
| **Contrarian (Polêmica)** | Desafia crença comum. Gera debate. | Negações ("Isso é mentira"), superlativos ("O maior erro"), contrastes ("Todo mundo faz X, mas...") | Comentários, debates, alcance viral |
| **Epifania (Wisdom Drop)** | Entrega valor condensado. Framework mental. | Imperativos ("Faça isso"), listas ("3 passos"), conclusões ("A chave é", "Portanto") | Salvamentos (saves), referência futura |
| **Bastidor (Vulnerabilidade)** | Humanização. Admissão de falha/fraqueza. Efeito Pratfall. | Pretérito imperfeito, afeto negativo ("medo", "erro", "vergonha"), 1ª pessoa | Lealdade, confiança, vínculo parassocial |
| **Narrativa (Jornada)** | História com início, meio e fim. Transporte narrativo. | Marcadores temporais ("Em 2015"), nomes próprios (NER), verbos de ação | Retenção (watch time) |
| **Entretenimento (Resenha)** | Humor, absurdo, interação dinâmica. | Sobreposição de falas, riso, gírias, interjeições, alta variância de tom | Compartilhamentos (shares) |
| **Revelação (Earned Secret)** | Experiência empírica exclusiva. Insider knowledge. | "Nos nossos testes", "O que ninguém fala", "Descobrimos que", dados proprietários | Autoridade, leads qualificados |

### Regra de Ouro
Um trecho pode ser multi-tipo (ex: Narrativa + Bastidor). O sistema deve gerar vetor de probabilidades, não classificação binária.

---

## 2. FRAMEWORKS ESTRATÉGICOS DE REFERÊNCIA

### 2.1 Pirâmide Reversa (Gary Vaynerchuk)
1. **Conteúdo Pilar** → Peça longa (podcast, live, vídeo)
2. **Micro-conteúdos** → Cortes, carrosséis, threads
3. **Nano-conteúdos** → Quotes, thumbnails, stories

Princípio: "Document, Don't Create" — o conteúdo pilar gera dezenas de peças derivadas.

### 2.2 Volume Nega a Sorte (Alex Hormozi)
- Não buscar O clipe perfeito, mas gerar múltiplos candidatos
- Para cada momento, propor 3 variações de gancho: DOR, SOLUÇÃO, CURIOSIDADE
- Hook-Retention-Reward como estrutura de todo corte
- Testar ganchos A/B sistematicamente

### 2.3 Content OS / Matriz Tópico x Formato (Justin Welsh)
- Eixo X: Tópicos principais do autor
- Eixo Y: Formatos/ângulos (Lista, História, Contrarianismo, Dados, Tutorial)
- Não procurar "cortes" — procurar "teses"
- Reutilização cíclica: repostar melhores ideias a cada 3-6 meses, mudando formato

### 2.4 Estratégia DOAC (Steven Bartlett)
- Trailers como mini-filmes (3 atos: mistério → conflito → cliffhanger)
- Priorizar densidade emocional sobre densidade informacional
- Respeitar pausas dramáticas (não remover silêncios significativos)
- Cliffhangers como funil para conteúdo completo

### 2.5 Remixagem Narrativa (Kaleb Karnow / Impaulsive)
- Mover frase de maior impacto para o INÍCIO (cold open)
- Criar estrutura não-linear: spoiler → contexto → resolução
- "Stranger Test": sem saber quem são as pessoas, o trecho faz sentido sozinho?

---

## 3. SCORING MULTIDIMENSIONAL

### 3.1 Modelo Híbrido: Viralidade × Autoridade × Retenção

| Dimensão | Peso (Crescimento Equilibrado) | Sinais a Detectar | Tipo de Conteúdo |
|----------|-------------------------------|-------------------|-----------------|
| **Awareness (Viralidade)** | 40% | Arousal emocional, hook forte, trend alignment, ritmo rápido | Topo de funil — alto alcance |
| **Engagement (Retenção)** | 30% | Arco narrativo, história pessoal, coerência início-meio-fim | Meio de funil — watch time |
| **Authority (Conversão)** | 30% | Information gain (novidade), lógica causal, terminologia técnica, earned secrets | Fundo de funil — leads e vendas |

### 3.2 Componentes do Score por Trecho

1. **Information Gap (IG)** — Força da curiosidade: perguntas, superlativos, negações, contrastes
2. **Emotional Magnitude (EM)** — Intensidade emocional (positiva OU negativa). Neutro = score baixo
3. **Semantic Coherence (SC)** — Trecho autocontido? Ideia completa? Faz sentido sozinho?
4. **Retention Proxy (RP)** — Ritmo de fala, ausência de pausas mortas, dinamismo
5. **Authority Depth (AD)** — Terminologia precisa, dados verificáveis, experiência empírica

### 3.3 Armadilhas a Evitar
- **Armadilha do Resumo**: Clipe que "encerra o assunto" — espectador não precisa do conteúdo completo
- **Armadilha da Descontextualização**: Clipe vende emoção diferente do tom real do episódio
- **Armadilha do Fora de Contexto**: Frase isolada distorce opinião do autor

---

## 4. ADAPTAÇÃO POR PLATAFORMA

### 4.1 Vídeo Curto Vertical (TikTok / Reels / Shorts)

**Estrutura do Corte de Alta Performance:**

| Segmento | Tempo | Função |
|----------|-------|--------|
| Hook | 00:00-00:03 | Pattern interrupt. Frase polêmica ou contraintuitiva. |
| Retenção | 00:03-00:45 | Valor + mudança visual a cada 2-4s. Legendas karaokê. |
| Clímax | 00:45-00:55 | Insight ou resolução prometida. Foco no rosto. |
| CTA Indireto | 00:55-01:00 | "Parte 2 no perfil" ou "Episódio completo no link" |

**Nuances por plataforma:**
- **TikTok**: Estética lo-fi aceita. Audio trending em volume baixo (3-5%). Responder comentários com vídeo.
- **Reels**: Polimento visual obrigatório. Carrosséis híbridos (vídeo + foto) em alta.
- **Shorts**: SEO indexável no Google. Títulos descritivos. Link direto para vídeo longo.

### 4.2 LinkedIn
- Duração maior (até 2-3 min)
- Tipos ideais: Epifania, Narrativa, Revelação
- Formato estrela: Carrossel PDF educacional (10 slides)
- "Zero-Click Content": valor inteiro no post, link como add-on
- Tom profissional, legendas sóbrias

### 4.3 YouTube Long-Form
- Capítulos (timestamps) indexáveis pelo Google
- Show notes como mini-artigos ricos em palavras-chave
- Canal unificado (nicho) vs separado (massa)

### 4.4 Newsletter / Blog
- Transformar insight de 5 min em artigo estruturado
- Framework "Library vs Publication" (Animalz): mix de evergreen + novidade
- BLUF (Bottom Line Up Front): conclusão primeiro, depois o "porquê"

### 4.5 Carrossel Instagram
- Slide 1: Título magnético + foto
- Slide 2: Gancho contextual ("No episódio X, fulano revelou...")
- Slides 3-8: Framework/solução visual
- Slide 9: TL;DR
- Slide 10: CTA suave

### 4.6 Twitter/X Thread
- Tweet 1: Tese contrarian ou dado surpreendente
- Tweets 2-8: Desdobramento com exemplos
- Tweet final: Resumo + CTA

---

## 5. PSICOLOGIA DA RETENÇÃO

### 5.1 Framework STEPPS (Jonah Berger)
- **S**ocial Currency — Faz quem compartilha parecer inteligente
- **T**riggers — Associado a algo do cotidiano
- **E**motion — Alta excitação (raiva, surpresa, humor)
- **P**ublic — Visível (imita comportamento alheio)
- **P**ractical Value — Útil e acionável
- **S**tories — Embalado em narrativa

### 5.2 Teoria do Gap de Informação (Loewenstein)
A curiosidade surge quando percebemos uma lacuna entre o que sabemos e o que queremos saber. O gancho ideal CRIA esse gap sem fechar.

### 5.3 Efeito Zeigarnik — Open Loops
Tarefas incompletas geram tensão cognitiva. Usar para:
- Iniciar com pergunta/afirmação chocante, atrasar resolução
- Fechar o micro-loop do clipe, mas deixar o macro-loop aberto para o conteúdo completo

### 5.4 Arousal Theory (Berger & Milkman)
Emoções de ALTA excitação (raiva, surpresa, humor, medo) geram mais compartilhamento que emoções de BAIXA excitação (tristeza, contentamento).

---

## 6. PIPELINE DE PRODUÇÃO OTIMIZADO

### Fluxo Recomendado (AI-Assisted, Human-Curated)

1. **Ingestão**: Upload do conteúdo longo (vídeo, áudio, transcrição)
2. **Transcrição**: Se necessário, usar Whisper/similar
3. **Segmentação Semântica**: Dividir por mudanças de tópico/ideia (não por tempo fixo)
4. **Classificação**: Cada segmento recebe tipo (taxonomia) + score multidimensional
5. **Seleção**: Top 10-15 candidatos por hora de conteúdo
6. **Variação de Ganchos**: 2-3 opções de hook por candidato
7. **Adaptação**: Reformatar para cada plataforma-alvo
8. **Curadoria Humana**: Revisão final — IA acerta tópico, humano acerta feeling
9. **Distribuição**: Agendar por plataforma

### Ferramentas de Referência
- **Opus Clip**: Scoring viral automático, auto-reframing
- **Castmagic**: Transcrição → texto estruturado (newsletters, posts)
- **Munch**: Trend intelligence, cruzamento com SEO
- **Riverside**: Gravação 4K local + Magic Clips
- **Descript**: Edição baseada em texto

---

## 7. CHECKLIST DE QUALIDADE POR TRECHO

### Teste Obrigatório (5 critérios)

1. **Standalone Test**: Faz sentido sem o contexto original? (Se "ele fez isso" sem saber quem é "ele" → reprovar)
2. **Hook Test**: Os primeiros 3 segundos param o scroll? Criam information gap?
3. **Value Test**: O espectador sai sabendo/sentindo algo novo?
4. **Coherence Test**: Tem início, desenvolvimento e conclusão?
5. **Brand Test**: Representa fielmente o tom e a mensagem do autor?

### Red Flags (rejeitar ou retrabalhar)
- Referências anafóricas sem contexto ("aquilo que falamos antes")
- Ironia/sarcasmo que pode ser mal interpretado fora de contexto
- Inversão de sentimento (contexto de condenação vira aprovação no corte)
- Disfluências excessivas sem valor autêntico
- Conclusão prematura (espectador não precisa ver mais)
