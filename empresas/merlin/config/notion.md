# Configuração Notion - Merlin

## Database Principal
- **Nome:** Content Machine
- **URL:** https://www.notion.so/c315be3c38e64b32a4bd7af0710c36f1
- **Data Source ID:** b9157cf2-89a6-4011-9b7b-050e44c64ea2
- **Página Pai:** Conteúdos — 3035a732-20f7-801f-b919-f94f3f1a27d4

## Propriedades do Database

| Propriedade | Tipo | Valores | Uso |
|---|---|---|---|
| Nome | title | texto livre | Nome do tema ou conteúdo |
| Status | status | Backlog / Selecionado / Produção / Revisão / Publicado / Arquivado | Kanban do fluxo |
| Tipo | select | Tema / Reel / Carrossel / YouTube / LinkedIn | Diferencia tema de conteúdo final |
| Pilar | select | Pilar 1 / Pilar 2 / Pilar 3 | Pilar editorial (definir nomes nos docs) |
| Subtema | select | A definir | Subtema específico da estratégia |
| Funil | select | TOFU / MOFU / BOFU | Posição no funil |
| Formato | multi_select | IG - Reels / IG - Carrossel / YouTube - Video / LinkedIn - Post | Formatos que o tema deve gerar |
| Skill Origem | select | Alquimista / Filósofo / Técnico / Manual | Qual skill gerou o tema |
| Score | number | 0-16 | Avaliação de potencial |
| Conteúdo Base | select | dinâmico | Referência ao conteúdo base de origem |
| ID Local | text | ex: 001-03-02 | Mapeamento com arquivo local |
| Origem | text | texto livre | Descrição do material de origem |
| Assign | person | pessoas do workspace | Responsável |
| Data | date | data | Data de postagem |

## Notas

- **Status:** O database é criado com status padrão do Notion (To Do / In Progress / Done). Para usar os nomes customizados (Backlog, Selecionado, etc.), renomear manualmente na UI do Notion.
- **Pilar:** Nomes genéricos (Pilar 1, 2, 3). Renomear após definir a estratégia de conteúdo da Merlin.
- **Subtema:** Vazio. Preencher após definir a estratégia.

## Fluxo de Status no Board

```
Backlog → Selecionado → Produção → Revisão → Publicado
                                ↘ (tema) Arquivado
```

## Sincronia Notion <-> Arquivos Locais

A sincronia é feita via comando manual ("sincroniza merlin").

### Regras:
1. Cada card no Notion tem um **ID Local** que mapeia para o arquivo na pasta correspondente
2. O corpo do card no Notion contém o briefing/conteúdo completo
3. Ao sincronizar: compara timestamps e atualiza o que foi modificado mais recentemente
4. Arquivos locais são a fonte de verdade para estrutura; Notion é a interface de edição
5. **Cards apagados no Notion NÃO apagam os arquivos locais** — os arquivos permanecem como registro permanente
