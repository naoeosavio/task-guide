# task-guide

Esta skill registra o trabalho de engenharia em arquivos numerados na pasta `tasks/`. O texto segue as regras ASD-STE100 na língua do usuário.

## Instalação

Clone o repositório na pasta de skills do seu agente:

```bash
git clone git@github.com:naoeosavio/task-guide.git ~/.claude/skills/task-guide
```

Se o seu agente usa outra pasta, altere o caminho.

## Atualização

```bash
git -C ~/.claude/skills/task-guide pull
```

## Estrutura

- `SKILL.md`: as regras principais da skill.
- `references/`: os detalhes que o agente lê quando precisa.
