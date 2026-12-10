# skill-limpar-codigo-app

Skill para o Claude que **limpa e otimiza o código de um app**, principalmente apps feitos com IA, que acumulam "lixo" a cada nova funcionalidade ou correção pedida: funções abandonadas, versões duplicadas (`formatDate2`, `formatDateNew`), imports soltos, código comentado, `console.log` e comentários óbvios.

A regra de ouro é **não mudar o comportamento do app**. Na dúvida, a skill não apaga: ela sinaliza.

## O que ela faz

| Etapa | O que acontece |
|---|---|
| 1. Preparar | Cria um branch no git, roda build/testes e mede o tamanho inicial (linha de base) |
| 2. Diagnosticar | Usa ferramentas reais: `knip`, `depcheck`, `tsc` (JS/TS); `vulture`, `ruff`, `deptry` (Python); `jscpd` (duplicação) |
| 3. Remover em lotes | Imports e variáveis sem uso → código comentado e logs → comentários óbvios → funções/arquivos sem referência → duplicações → dependências → assets órfãos. Um commit por lote |
| 4. Otimizar | Só com medição: N+1, re-renderizações, bibliotecas pesadas, imagens, queries. Se não melhorar, reverte |
| 5. Simplificar | Quebra funções enormes, melhora nomes, aplica retornos antecipados e formatador |
| 6. Verificar | Build, lint e testes iguais ou melhores que a linha de base |
| 7. Relatório | Antes → depois, o que saiu, ganhos medidos e uma lista de **suspeitos não removidos** para você decidir |

Ela nunca remove sem perguntar: migrações de banco, código chamado dinamicamente, endpoints públicos, feature flags, configs de deploy/CI e variáveis de ambiente.

## Como instalar

### Claude (app ou claude.ai)

1. Baixe o arquivo `limpar-codigo-app.skill` da página [Releases](../../releases) ou deste repositório
2. Em **Configurações → Capacidades → Skills**, faça o upload do arquivo

### Claude Code

Copie a pasta para o diretório de skills:

```bash
git clone https://github.com/Albopbix/skill-limpar-codigo-app
mkdir -p ~/.claude/skills/limpar-codigo-app
cp skill-limpar-codigo-app/SKILL.md ~/.claude/skills/limpar-codigo-app/
```

No Windows: `%USERPROFILE%\.claude\skills\limpar-codigo-app\`

### Outras IAs (Cursor, Antigravity, Copilot...)

O `SKILL.md` é Markdown puro. Cole o conteúdo nas regras do projeto (`.cursor/rules`, `AGENTS.md` etc.) ou anexe ao pedir a limpeza.

## Como usar

Basta pedir de forma natural, dentro do projeto:

```
Limpa o código desse app, tira tudo que não serve pra nada e deixa mais rápido.
```

## Para evitar o lixo daqui pra frente

Coloque nas instruções do projeto (`CLAUDE.md`, regras do Cursor/Antigravity):

- "Ao alterar uma funcionalidade, remova o código antigo que ela substitui. Não crie versões paralelas (v2, new, old)."
- "Não deixe console.log, código comentado nem comentários óbvios."
- "Antes de criar uma função, procure se já existe uma equivalente."

## Licença

MIT — veja [LICENSE](LICENSE).
