<!-- Gerado a partir de docs/README.md no commit 1356a49d362719a8c421c211897bb115f84c76df — não editar aqui; edite em docs/ e deixe o workflow publicar. -->

# Documentação

Índice da documentação detalhada do jogo. A porta de entrada do projeto é o
[`README.md`](https://github.com/guiguetz/godot-simulator-game/blob/main/README.md) na raiz; aqui fica o detalhe por tema.

O **wiki** do repositório é gerado automaticamente a partir desta pasta
([ADR 003](ADR-003-onde-vive-a-documentacao)) — edite sempre em `docs/`,
nunca no wiki.

## Conteúdo

| Documento | Assunto |
|---|---|
| [`github-projects.md`](Github-projects) | Board, campos, labels, views e fluxo de trabalho |
| [`workflow.md`](Workflow) | Fluxos do dia a dia: assumir issue, criar novo, automações |
| [`player.md`](Player) | Movimento do personagem e caixa de andabilidade |
| [`world.md`](World) | Terreno, `walkable`/`tillable` e aração com a enxada |
| [`checkup.md`](Checkup) | Checkup de consistência (planos, issues, board, labels) |
| [`sync-wiki.md`](Sync-wiki) | Como o wiki é gerado a partir de `docs/` |
| [`adr/`](ADR-Home) | Decisões de arquitetura (ADRs) |

## Onde fica cada coisa

- **`README.md`** (raiz) — visão geral, controles, sistemas em uma linha, mapa
  de scripts, como rodar/testar.
- **`docs/<topico>.md`** — detalhe de um tema (save/load, pesca, terreno, …).
- **`docs/adr/`** — decisões tomadas, com contexto e alternativas descartadas.
- **`plans/NNN-*.md`** — trabalho futuro (roadmap), espelhado em issues no
  GitHub Projects.

> Regras de contribuição (bug → issue, funcionalidade → plano, implementação →
> doc) estão no [`AGENTS.md`](https://github.com/guiguetz/godot-simulator-game/blob/main/AGENTS.md) da raiz.
