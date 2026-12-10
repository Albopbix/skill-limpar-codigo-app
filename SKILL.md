---
name: "limpar-codigo-app"
description: "Limpa e otimiza o código de um app (feito com IA ou não): remove código morto, duplicado e dependências inúteis sem quebrar nada. Use ao pedir limpar, enxugar ou otimizar código."
---

# Limpar código de app

Objetivo: deixar o código menor, mais legível e mais rápido **sem mudar o comportamento do app**. Apps gerados com IA acumulam lixo a cada pedido (funções abandonadas, versões duplicadas, imports soltos, comentários explicativos, logs de debug). Esta skill remove esse lixo com segurança.

Regra de ouro: **na dúvida, não apague — sinalize.** Código que parece morto pode ser chamado por string, rota, reflexão, config ou outro serviço.

## 1. Preparar (obrigatório antes de mexer)

1. Confirme que o projeto está em git. Se não estiver, rode `git init && git add -A && git commit -m "antes da limpeza"`. Se estiver, crie um branch: `git checkout -b limpeza-codigo`.
2. Identifique a stack (package.json, requirements.txt/pyproject, pubspec.yaml, etc.) e os comandos de build, lint e teste.
3. Rode build e testes **antes** e anote o resultado (linha de base). Se não houver testes, anote isso e faça um teste de fumaça: o app sobe? as telas principais abrem?
4. Meça o tamanho inicial: número de arquivos, linhas (`cloc` ou `wc -l`), tamanho do bundle se for frontend.

## 2. Diagnosticar com ferramentas (não só leitura)

Use a ferramenta da stack; instale se faltar.

- **JS/TS:** `npx knip` (arquivos, exports e dependências não usados), `npx depcheck`, `npx tsc --noEmit`, ESLint com `no-unused-vars` e `eslint-plugin-unused-imports`.
- **Python:** `vulture .` (código morto), `ruff check --select F401,F841,ERA` (imports, variáveis, código comentado), `pip-autoremove`/`deptry` (dependências).
- **Outras:** o linter/analisador padrão da linguagem com regras de "unused".
- **Duplicação:** `npx jscpd .` (funciona para várias linguagens).

Monte uma lista de achados por categoria antes de editar.

## 3. O que remover (em lotes, nesta ordem)

Faça um lote por vez, rodando build/testes e um commit após cada lote.

1. **Imports, variáveis e parâmetros não usados.**
2. **Código comentado** (blocos de código velho dentro de comentários) e **logs de debug** (`console.log`, `print`) que não fazem parte do produto.
3. **Comentários que só explicam o óbvio** ("aqui criamos a função que soma"). Mantenha comentários que explicam *por quê*, regras de negócio, TODOs reais e docstrings de API pública.
4. **Funções, componentes, arquivos e rotas sem referência.** Antes de apagar, procure o nome em todo o repo (`grep -rn "nome"`), incluindo strings, configs, rotas, templates, testes e arquivos de build. Só remova se não houver nenhuma referência.
5. **Duplicações:** quando a IA criou `formatDate`, `formatDate2`, `formatDateNew`, escolha uma, redirecione as chamadas e apague as outras.
6. **Dependências não usadas** do package.json/requirements. Rode a instalação limpa depois para confirmar.
7. **Assets órfãos** (imagens, fontes, CSS) sem referência.

Nunca remova sem perguntar: migrações de banco, código chamado por nome dinâmico/reflexão, endpoints públicos de API, feature flags, arquivos de config de deploy/CI, variáveis de ambiente.

## 4. Otimizar desempenho (só com evidência)

Otimize apenas o que é medido ou claramente desperdício. Candidatos comuns em apps feitos com IA:

- Chamadas de rede/banco repetidas ou dentro de loops (N+1) → agrupar, cachear ou mover para fora do loop.
- Frontend: re-renderizações desnecessárias (`useMemo`/`useCallback`/`memo` só onde há custo real), listas grandes sem virtualização, bibliotecas pesadas importadas inteiras (importe só o módulo usado), imagens sem compressão/lazy loading, falta de code splitting em rotas.
- Backend: queries sem índice, `SELECT *` desnecessário, trabalho síncrono pesado no caminho da requisição.
- Estruturas erradas (busca em lista dentro de loop → usar set/dict).

Meça antes e depois (tempo, tamanho do bundle, número de requisições). Se não melhorar, reverta.

## 5. Simplificar sem mudar comportamento

- Funções enormes → quebrar em funções menores com nomes claros.
- Nomes confusos → renomear (com busca/substituição em todo o repo).
- Condicionais aninhadas → retornos antecipados.
- Rode o formatador da stack (Prettier, Black/ruff format) no final.

Não reescreva arquiteturas inteiras nem troque bibliotecas nesta skill; isso é outra tarefa.

## 6. Verificar

1. Build, lint e testes passam igual ou melhor que a linha de base.
2. Teste de fumaça das funcionalidades principais.
3. Compare métricas: linhas, arquivos, dependências, tamanho do bundle.

Se algo quebrou, reverta o último lote (`git revert` ou `git reset` do commit do lote) em vez de remendar.

## 7. Relatório final

Entregue ao usuário, curto:

- Antes → depois: linhas, arquivos, dependências, bundle/tempo medido.
- O que foi removido por categoria (com contagem).
- Otimizações feitas e o ganho medido.
- **Lista "suspeitos, não removidos"**: itens que parecem mortos mas podem ter uso dinâmico — para o usuário decidir.
- Como desfazer: nome do branch e commits.

## Prevenir o lixo daqui pra frente

Sugira ao usuário incluir nas instruções do projeto (CLAUDE.md, regras do Cursor/Antigravity etc.):

- "Ao alterar uma funcionalidade, remova o código antigo que ela substitui. Não crie versões paralelas (v2, new, old)."
- "Não deixe console.log, código comentado nem comentários óbvios."
- "Antes de criar uma função, procure se já existe uma equivalente."