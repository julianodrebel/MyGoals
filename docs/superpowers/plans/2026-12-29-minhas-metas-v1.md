# Minhas Metas V1 — plano de implementação

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** app web pessoal de metas com uma única meta principal na página inicial, perguntas da nova identidade, plano de ação, check-in diário e progresso.

**Architecture:** um único `index.html` (HTML, CSS e ES module) servido pela Cloudflare como asset estático. O navegador fala direto com o Supabase, no schema `metas`. Três funções SQL cuidam do que precisa gravar tudo ou nada; os cálculos são funções puras no navegador.

**Tech Stack:** HTML/CSS/JS sem build, `@supabase/supabase-js@2` pelo jsDelivr, Supabase (Auth e Postgres com RLS), Cloudflare Workers.

**Spec:** a aba de detalhamento deste documento; na Task 1 ela vira `docs/superpowers/specs/2026-12-28-minhas-metas-v1-design.md`. Regras, textos, estados de tela, SQL e critérios de aceite estão lá e não se repetem aqui.

**Referência:** `C:\Fontes\MyFlashcards`. Copiar dele o que for igual, buscando pelos marcadores `// ---------- nome ----------` e `/* ---------- nome ---------- */`.

## Global Constraints

- Tudo em `index.html`. Sem `package.json`, build, framework ou outro arquivo JS/CSS. Única biblioteca: `https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2/+esm`.
- `SUPABASE_URL` e a chave *publishable* iguais às do `MyFlashcards`; `SCHEMA = 'metas'`. Nunca `service_role`. O app nunca envia `user_id`.
- Nomes em português; `carregarX()` busca, `desenharX()` renderiza; estado em `let` no módulo, e toda variável de estado entra em `limparEstado()`.
- `innerHTML` com template string e **todo texto por `esc()`**. Listas usam delegação de eventos com `data-*`.
- `aviso(msg)` e `aviso(msg, true)`; erros começam com “Não foi possível …”. Nada de `alert()` ou `confirm()`.
- Todo “hoje” vem de `hojeDaMeta()`. Nunca `toISOString()` sobre a hora atual para obter um dia.
- Listas que podem crescer usam `buscarTudo()`, porque o PostgREST devolve no máximo 1.000 linhas.
- Tokens do `DESIGN.md`, sem hex novo; um breakpoint em 960 px; alvos de 44 px ou mais; inputs de 16 px ou mais; só um `.primario` por tela.
- Interface em pt-BR; `README.md` e commits em inglês, no formato Conventional Commits.
- Trabalho em `feature/v1`, criada de `develop`, que sai de `main`. Commit só com autorização do Juliano. **Push nunca sem pedido explícito, porque é deploy.**
- Verificação: autotestes com `?testes` na URL (`autotestes: N ok, 0 falhas`) e teste manual em 375 px e em 960 px ou mais, com o console sem erros.

## Review Focus

1. **Volta do login com Google:** o Supabase devolve a sessão no `#` da URL. O roteador não pode tratar isso como tela nem apagar antes da leitura. Tasks 2 e 4.
2. **Fechar as perguntas antes de salvar:** trocar de tela menos de 1 segundo depois de digitar não pode perder a resposta. Task 5.
3. **Rede caindo ou toque duplo ao marcar:** a marca volta ao estado anterior, com aviso, e dois toques rápidos não gravam em dobro. Task 7.
4. **Meta alterada em outro aparelho:** abrir uma meta excluída leva a Metas com aviso; trocar a principal com dados velhos não deixa duas. Task 4.
5. **Números digitados em português:** `86,5` e `10.000` são 86,5 e dez mil. Texto inválido mostra erro no campo e não grava. Tasks 2, 3 e 9.

## Arquivos

| Arquivo | Responsabilidade |
| --- | --- |
| `index.html` | O app inteiro |
| `README.md` | Em inglês: funcionalidades, como rodar, SQL completo |
| `CLAUDE.md` | Regras do projeto e decisões |
| `DESIGN.md` | Visual: base do Flashcards e componentes novos |
| `wrangler.jsonc`, `.assetsignore`, `.gitignore` | Publicação |
| `docs/superpowers/specs/`, `docs/superpowers/plans/` | Detalhamento e este plano |

Blocos do `<script>`, nesta ordem: configuração, utilidades, cálculos, autenticação, rotas, dados, metas (lista), editor de meta, hoje, detalhe da meta, identidade, plano de ação, afirmações, progresso, cadastro, autotestes.

## Tasks

São dez tarefas em sequência, porque todas mexem no mesmo `index.html`. Ao fim da Task 7 o sistema já serve para o dia a dia.

### Task 1: Base do projeto

**Files:** Create: `index.html`, `CLAUDE.md`, `DESIGN.md`, `wrangler.jsonc`, `.assetsignore`, `.gitignore`, `docs/superpowers/specs/2026-12-28-minhas-metas-v1-design.md`, `docs/superpowers/plans/2026-12-29-minhas-metas-v1.md`. Modify: `README.md`.

**Interfaces:**

- Consumes: `MyFlashcards` (login, menu da conta, abas, diálogos, utilidades, CSS base).
- Produces: `$`, `$$`, `supabase`, `esc(s)`, `isoLocal(d)`, `inicioDoDia(agora, horaVirada = 4)`, `plural(n, um, varios)`, `buscarTudo(montarConsulta)`, `svg(d, extra)`, `ICONE`, `aviso(msg, erro)`, `mostrarErroDialogo(id, msg)`, `limparEstado()`, `mostrarTela(session)`, `usuarioAtual`, `rodarAutotestes()` com `igual` e `igualJson`.
- Produces: `confirmar({ titulo, texto, acao, perigo = false }) → Promise<boolean>`, sobre `#dialogo-confirmar`. Cancelar, Esc e tocar fora resolvem `false`.

* [ ] **Step 1:** criar `develop` a partir de `main` e `feature/v1` a partir de `develop`.
* [ ] **Step 2:** copiar `.assetsignore` e `.gitignore`; adaptar `wrangler.jsonc` com `name: metas` e o domínio `metas.julianodrebel.com.br`.
* [ ] **Step 3:** criar `index.html` com login, menu da conta e duas abas, `section#aba-hoje` e `section#aba-metas`, mais `section#aba-meta` (detalhe, sem botão na barra). A `.tabbar` passa a ter 2 colunas. Remover tudo o que é de cartão, FSRS e Markdown. Marca: alvo de três círculos (`r` 9, 5 e 1) no quadrado laranja, com o nome “Minhas Metas”.
* [ ] **Step 4:** implementar `confirmar()` e deixar em `rodarAutotestes()` só `isoLocal` e `inicioDoDia`.
* [ ] **Step 5:** escrever `README.md` com o SQL do detalhamento, copiado sem mudanças. Adaptar `CLAUDE.md` e `DESIGN.md`. Salvar o detalhamento e este plano em `docs/superpowers/`.
* [ ] **Step 6 (Juliano):** rodar o SQL no SQL Editor e acrescentar `metas` em *Exposed schemas*, junto com `public`, `financas`, `english` e `flashcards`. Abrir um dos outros apps para confirmar que continua funcionando.
* [ ] **Step 7:** `npx serve .` e abrir `http://localhost:3000/?testes`. Esperado: `autotestes: N ok, 0 falhas`; login com e-mail entra; as abas trocam; sair volta ao login.
* [ ] **Step 8:** commit `chore: scaffold Minhas Metas app`.

### Task 2: Cálculos

**Files:** Modify: `index.html` (blocos cálculos e autotestes).

**Interfaces** (puras; dia = texto `AAAA-MM-DD`; `feitas` = `Map` de `"acaoId|segunda"` para quantidade; `marcadas` = `Set` de `"acaoId|dia"`):

| Função | Devolve |
| --- | --- |
| `hojeDaMeta(agora = new Date())` | dia com corte às 4h |
| `somarDias(dia, n)`, `diffDias(de, ate)` | dia; número |
| `diaSemana(dia)`, `segundaDe(dia)` | 1 (segunda) a 7; dia |
| `rotinaNoDia(rotina, dia, meta, paradas)` | booleano: válida e prevista no dia |
| `esperadasNaSemana(rotina, segunda, meta, paradas)` | número |
| `resumoSemana(rotinas, segunda, meta, paradas, feitas)` | `{ fez, total }` |
| `constancia(rotinas, hoje, meta, paradas, feitas)` | 0 a 100, ou `null` sem semana fechada |
| `agruparRotinas(acoes, hoje)` | `[{ atual, futura, versoes, encerrada }]`, uma entrada por cadeia de `substitui_id` |
| `etapasDoDia(etapas, dia)` | `[{ etapa, situacao }]`: `atrasada`, `hoje`, `proxima`, `feita` |
| `faltamNoDia(rotinas, etapas, dia, meta, paradas, marcadas, feitas)` | número |
| `progressoNumero(inicial, atual, alvo)` | 0 a 100 |
| `tempoDaMeta(meta, hoje)` | `{ passaram, faltam }`; `faltam` é `null` sem prazo |
| `sequencia(dias, hoje)` | número (copiar do Flashcards) |
| `estadoHoje(metas)` | `sem-metas`, `escolher`, `sem-ativas` ou `principal` |
| `lerNumero(texto)`, `fmtNumero(n)` | número ou `null`; texto em pt-BR |
| `textoFrequencia(rotina)` | “4x por semana”, “todos os dias”, “seg, qua e sex” |
| `lerRota(hash)` | `{ tela, id?, segmento? }` ou `null` se não for rota do app |

- [ ] **Step 1:** acrescentar estes autotestes. Eles passaram contra uma implementação de referência, nos fusos de São Paulo e UTC.

```js
// datas
igual(hojeDaMeta(new Date('2026-12-29T01:30')), '2026-12-28', 'dia 1h30');
igual(hojeDaMeta(new Date('2026-12-28T23:30')), '2026-12-28', 'dia 23h30');
igual(hojeDaMeta(new Date('2026-12-29T04:00')), '2026-12-29', 'dia 4h');
igual(somarDias('2026-12-31', 1), '2027-01-01', 'somarDias');
igual(diffDias('2027-01-05', '2027-12-28'), 357, 'diffDias');
igual(diaSemana('2027-01-03'), 7, 'domingo');
igual(segundaDe('2027-01-03'), '2026-12-28', 'segundaDe');
// rotinas e semana
const meta = { inicio: '2026-12-01', prazo: '2027-12-28' };
const seg = '2026-12-28';
const todos = [1, 2, 3, 4, 5, 6, 7];
igual(esperadasNaSemana({ inicio: seg, vezes_semana: 4 }, seg, meta, []), 4, 'esp 4x');
igual(esperadasNaSemana({ inicio: '2027-01-02', vezes_semana: 4 }, seg, meta, []), 2, 'esp sábado');
igual(esperadasNaSemana({ inicio: '2026-12-30', dias_semana: [1, 3, 5] }, seg, meta, []), 2, 'esp seg/qua/sex');
igual(esperadasNaSemana({ inicio: '2026-12-01', dias_semana: todos }, seg, meta, [{ inicio: '2026-12-30', fim: '2027-01-02' }]), 4, 'esp parada');
igual(esperadasNaSemana({ inicio: '2026-12-01', vezes_semana: 4 }, seg, meta, [{ inicio: '2026-12-20', fim: null }]), 0, 'esp parada aberta');
igual(esperadasNaSemana({ inicio: seg, vezes_semana: 4 }, seg, { inicio: '2027-01-01' }, []), 3, 'esp meta futura');
igual(rotinaNoDia({ inicio: seg, dias_semana: [1, 3, 5] }, '2026-12-29', meta, []), false, 'não aparece na terça');
const rotinas = [{ id: 't', inicio: seg, vezes_semana: 4 }, { id: 'd', inicio: seg, dias_semana: todos }];
const feitas = new Map([[`t|${seg}`, 5], [`d|${seg}`, 5], ['t|2027-01-04', 1]]);
igualJson(resumoSemana(rotinas, seg, meta, [], feitas), { fez: 9, total: 11 }, 'semana');
igual(constancia(rotinas, '2027-01-05', meta, [], feitas), 82, 'constância');
igual(constancia(rotinas, '2026-12-30', meta, [], feitas), null, 'primeira semana');
// versões de rotina
const v1 = { id: 'a', tipo: 'rotina', inicio: seg, fim: '2027-01-10', vezes_semana: 4 };
const v2 = { id: 'b', tipo: 'rotina', inicio: '2027-01-11', substitui_id: 'a', vezes_semana: 5 };
igual(agruparRotinas([v1, v2], '2027-01-06').length, 1, 'uma linha só');
igual(agruparRotinas([v1, v2], '2027-01-06')[0].futura.id, 'b', 'troca pendente');
igual(agruparRotinas([v1, v2], '2027-01-11')[0].atual.id, 'b', 'troca feita');
igual(agruparRotinas([v1], '2027-01-12')[0].encerrada, true, 'encerrada');
// etapas
const e = (id, posicao, prazo, concluida_em = null) => ({ id, posicao, prazo, concluida_em });
const situacoes = (lista, dia) => etapasDoDia(lista, dia).map((x) => `${x.etapa.id}:${x.situacao}`).join(' ');
igual(situacoes([e('x', 1, '2027-01-04'), e('y', 0, '2027-01-05'), e('z', 2, null)], '2027-01-05'), 'y:hoje x:atrasada', 'etapas urgentes');
igual(situacoes([e('x', 1, '2027-01-15'), e('y', 0, null)], '2027-01-05'), 'y:proxima', 'próxima etapa');
igual(situacoes([e('x', 0, null, '2027-01-05')], '2027-01-05'), 'x:feita', 'feita no dia');
igual(faltamNoDia(rotinas, [e('x', 0, '2027-01-05'), e('y', 1, null)], '2027-01-05', meta, [], new Set(['d|2027-01-05']), feitas), 2, 'faltam');
igual(faltamNoDia(rotinas, [], '2027-01-01', meta, [], new Set(['d|2027-01-01']), feitas), 0, 'semana cumprida não falta');
// progresso
igual(progressoNumero(90, 86, 80), 40, 'número desce');
igual(progressoNumero(90, 92, 80), 0, 'número voltou');
igual(progressoNumero(0, 12000, 10000), 100, 'número passou');
igualJson(tempoDaMeta({ inicio: '2026-12-28', prazo: '2027-12-28' }, '2027-01-05'), { passaram: 8, faltam: 357 }, 'tempo');
igualJson(tempoDaMeta({ inicio: '2026-12-28', prazo: null }, '2027-01-05'), { passaram: 8, faltam: null }, 'sem prazo');
igual(sequencia(new Set(['2026-12-26', '2026-12-27']), '2026-12-28'), 2, 'sequência até ontem');
// tela e entrada
igual(estadoHoje([]), 'sem-metas', 'hoje vazio');
igual(estadoHoje([{ status: 'ativa', principal: false }]), 'escolher', 'hoje escolher');
igual(estadoHoje([{ status: 'concluida', principal: false }]), 'sem-ativas', 'hoje sem ativas');
igual(estadoHoje([{ status: 'ativa', principal: true }]), 'principal', 'hoje principal');
igual(lerNumero('86,5'), 86.5, 'vírgula');
igual(lerNumero('10.000'), 10000, 'milhar');
igual(lerNumero('1.234,56'), 1234.56, 'milhar e vírgula');
igual(lerNumero('86.5'), 86.5, 'ponto decimal');
igual(lerNumero('oitenta'), null, 'texto');
igual(textoFrequencia({ dias_semana: [5, 1, 3] }), 'seg, qua e sex', 'dias');
igual(textoFrequencia({ dias_semana: todos }), 'todos os dias', 'todo dia');
igual(textoFrequencia({ vezes_semana: 4 }), '4x por semana', 'vezes');
igual(lerRota('#access_token=abc'), null, 'volta do Google não é rota');
igual(lerRota('#meta/00000000-0000-0000-0000-000000000001').segmento, 'plano', 'rota padrão');
```

- [ ] **Step 2:** abrir com `?testes`. Esperado: `ReferenceError` na primeira função que falta.
- [ ] **Step 3:** implementar as funções da tabela. Contas entre dias usam `Date.parse(dia + 'T00:00:00Z')`, sem fuso. O feito de cada rotina é limitado ao esperado dela. Uma parada cobre `inicio <= dia < fim`.
- [ ] **Step 4:** abrir com `?testes`. Esperado: `0 falhas`.
- [ ] **Step 5:** commit `feat: add goal, routine and progress calculations`.

### Task 3: Metas (dados, lista e formulário)

**Files:** Modify: `index.html` (blocos dados, metas, editor de meta).

**Interfaces:**

- Consumes: `confirmar`, `buscarTudo`, `lerNumero`, `segundaDe`, `hojeDaMeta`.
- Produces (estado): `metas`, `acoes`, `paradas` (listas); `marcadas` (`Set`), `feitas` (`Map`), `checkins` (`Set` de dias), `afirmacoes` e `medicoes` (`Map` de meta para lista).
- Produces: `carregarTudo() → Promise<boolean>`, `metaPrincipal()`, `metaPorId(id)`, `rotinasDa(metaId)`, `etapasDa(metaId)`, `paradasDa(metaId)`, `valorAtual(meta) → number | null`, `desenharMetas()`, `abrirDialogoMeta(id?)`.
- Produces: `tornarPrincipal(id)`, `mudarStatus(id, status)`, `excluirMeta(id)`; as três pedem confirmação quando a spec manda, recarregam tudo e devolvem `Promise<boolean>`.

* [ ] **Step 1:** `carregarTudo()` busca em paralelo metas, ações, paradas, medições, marcações a partir de `segundaDe(somarDias(hojeDaMeta(), -7))`, os 400 check-ins mais recentes e as afirmações. Monta `feitas` a partir das marcações. Um erro em qualquer consulta mantém o estado anterior e avisa.
* [ ] **Step 2:** aba Metas com a ordem, as seções recolhidas e o menu ⋯ da spec. Todas as ações de situação usam `supabase.rpc`: `definir_principal` com `p_meta_id`; `mudar_status` com `p_meta_id`, `p_status` e `p_hoje`.
* [ ] **Step 3:** `#dialogo-meta` com os campos do passo 1. Prazo precisa ser depois do início; os três campos do número vêm juntos ou vazios; inicial e alvo diferentes. Erros em `.erro-dialogo`, sem fechar.
* [ ] **Step 4:** “Tornar principal” vem ligado se não houver principal. Se houver, a meta é inserida com `principal: false` e depois passa por `definir_principal`, após a confirmação.
* [ ] **Step 5 (verificar):** criar A (vira principal) e B; tornar B principal: só B tem o selo. Alvo `10.000` grava 10000 e `86,5` grava 86.5; `oitenta` mostra erro e não grava. Título `<img src=x onerror=alert(1)>` aparece como texto.
* [ ] **Step 6 (verificar):** pausar B: a seção muda e nenhuma fica principal. Reativar: volta sem selo. Excluir pede confirmação.
* [ ] **Step 7:** commit `feat: add goals list and single main goal`.

### Task 4: Rotas e página inicial

**Files:** Modify: `index.html` (blocos rotas, hoje e casca do detalhe da meta).

**Interfaces:**

- Consumes: `lerRota`, `estadoHoje`, `metaPrincipal`, `carregarTudo`, `progressoNumero`, `tempoDaMeta`.
- Produces: `irPara(hash)`, `aplicarRota()`, `diaSelecionado` (estado), `desenharHoje()`, `desenharMeta(id, segmento)`, com os segmentos em `#meta-corpo`.

* [ ] **Step 1:** `aplicarRota()` roda no `hashchange` e depois de entrar. Com `lerRota()` igual a `null`, mostra Hoje; só escreve `#hoje` depois que existe sessão. As abas passam a chamar `irPara()`.
* [ ] **Step 2:** Hoje com o cabeçalho de data (de hoje até 7 dias atrás) e o bloco `.meta-principal`, o único com título grande e destaque laranja. Os sete estados da tabela da spec usam os textos de lá; os que dependem de plano e afirmações entram nas Tasks 7 e 8.
* [ ] **Step 3:** detalhe com cabeçalho, menu ⋯ e segmentos Plano, Identidade e Progresso, vazios por enquanto. Meta inexistente: `irPara('#metas')` e aviso “Essa meta não existe mais”.
* [ ] **Step 4:** ao voltar a aba do navegador para visível, chamar `carregarTudo()` e redesenhar, sem fechar diálogo aberto nem trocar um campo em edição.
* [ ] **Step 5 (verificar):** abrir o app mostra a principal sem toque; percorrer os estados sem meta, escolher, sem ativas, começa em N dias e prazo vencido. O botão voltar sai do detalhe para a tela anterior.
* [ ] **Step 6 (verificar):** abrir `http://localhost:3000/#access_token=x&error=y` sem sessão: a tela de login aparece, sem erro no console. O login real com Google é testado na Task 10.
* [ ] **Step 7 (verificar):** com o app em duas janelas, excluir na primeira a meta aberta na segunda e voltar à segunda: vai para Metas com aviso. Trocar a principal nas duas: sobra uma.
* [ ] **Step 8:** commit `feat: add home page centered on the main goal`.

### Task 5: Nova identidade e cadastro em passos

**Files:** Modify: `index.html` (blocos identidade e cadastro).

**Interfaces:**

- Consumes: `desenharMeta`, `abrirDialogoMeta`, `metaPorId`.
- Produces: `PERGUNTAS` (`[{ tema, chave, texto }]`, as 15 da spec), `respostas` (`Map` de meta para objeto chave → texto), `carregarRespostas(metaId)`, `desenharPerguntas(container, metaId, tema?)`, `salvarPendentes() → Promise<boolean>`.
- Produces: `cadastro` (`{ metaId, passo }` ou `null`), `iniciarCadastro(metaId)`, `desenharCadastro()`, com os passos 2 a 4 registrados por número.

* [ ] **Step 1:** `desenharPerguntas()` com um `textarea` por pergunta e contador “9 de 15 respondidas”. Salva ao sair do campo ou 1 segundo depois da última tecla.
* [ ] **Step 2:** gravar com `upsert({ meta_id, pergunta, resposta, updated_at }, { onConflict: 'meta_id,pergunta' })`; texto vazio apaga a linha. Mostrar “Salvo” ou “Não salvou. Tentar de novo”, com o texto mantido no campo.
* [ ] **Step 3:** toda troca de rota, de passo e de aba do navegador chama `salvarPendentes()` antes. Se falhar, a troca de rota ou de passo não acontece. Fechar a janela com algo pendente mostra o aviso padrão do navegador (`beforeunload`).
* [ ] **Step 4:** o cadastro começa ao criar a meta: “Passo 2 de 4”, um tema por tela, com “Continuar” e “Continuar depois”. Nesta task, o passo 2 termina no detalhe da meta.
* [ ] **Step 5 (verificar):** digitar e tocar em outra aba em menos de 1 segundo: ao voltar, a resposta está lá. No modo offline do DevTools: aparece “Não salvou”, o texto fica e tentar de novo com rede grava.
* [ ] **Step 6 (verificar):** recarregar no meio do cadastro: a meta e as respostas salvas continuam. Criar só com título funciona.
* [ ] **Step 7:** commit `feat: add new identity questions`.

### Task 6: Plano de ação

**Files:** Modify: `index.html` (bloco plano de ação; passo 3 do cadastro).

**Interfaces:**

- Consumes: `agruparRotinas`, `textoFrequencia`, `resumoSemana`, `rotinasDa`, `etapasDa`, `confirmar`.
- Produces: `desenharPlano(container, metaId)`, `abrirDialogoRotina(metaId, id?)`, `abrirDialogoEtapa(metaId, id?)`, `reordenar(tabela, itens)`, que grava `posicao` igual ao índice e serve também às afirmações.

* [ ] **Step 1:** listar rotinas e etapas, com “Adicionar rotina” e “Adicionar etapa”. Rotinas encerradas ficam em uma seção recolhida. Reordenar com “Mover para cima” e “Mover para baixo” no menu ⋯.
* [ ] **Step 2:** diálogo da rotina com a escolha entre “Dias fixos” (sete botões com `aria-pressed`) e “Vezes por semana” (1 a 7). Rotina nova grava `inicio: hojeDaMeta()`.
* [ ] **Step 3:** ao editar, mudar o título altera `atual` e `futura`. Mudar a frequência chama `trocar_frequencia` com o id da `futura`, se existir, senão da `atual`, e avisa a partir de quando vale.
* [ ] **Step 4:** encerrar grava `fim: hojeDaMeta()` na atual e apaga a futura. Excluir apaga todas as `versoes`, com a confirmação “Excluir apaga também as marcações”.
* [ ] **Step 5:** etapa com título e prazo opcional; marcar no detalhe grava `concluida_em: hojeDaMeta()` e desmarcar grava `null`.
* [ ] **Step 6 (verificar):** criar rotina 4x e mudar para 5x no mesmo dia, sem marcar: muda na hora. Inserir uma marcação pelo SQL Editor e mudar de novo: aparece uma linha só, “muda para … em” a próxima segunda. Mudar outra vez altera só a futura, sem erro.
* [ ] **Step 7 (verificar):** meta pausada mostra o plano sem nenhum botão de edição. Salvar rotina sem dia escolhido mostra erro no diálogo.
* [ ] **Step 8:** commit `feat: add action plan with routines and steps`.

### Task 7: Marcar ações na página inicial

**Files:** Modify: `index.html` (bloco hoje).

**Interfaces:**

- Consumes: `rotinaNoDia`, `etapasDoDia`, `resumoSemana`, `faltamNoDia`, `marcadas`, `feitas`, `diaSelecionado`.
- Produces: `alternarMarcacao(acaoId, dia) → Promise<void>`, `alternarEtapa(etapaId, dia) → Promise<void>`, `desenharAcoesDoDia(container, metaId, dia)`.

* [ ] **Step 1:** ações do dia da principal, etapas com a situação em texto e “Semana: 3 de 11”. Sem plano, o convite “Monte o plano de ação”. Antes do início da meta, nenhuma ação.
* [ ] **Step 2:** `alternarMarcacao()` muda `marcadas` e `feitas`, redesenha e só então grava: `upsert` com `ignoreDuplicates: true` para marcar, `delete` para desmarcar. Se falhar, desfaz as duas e avisa.
* [ ] **Step 3:** enquanto uma gravação da mesma ação e do mesmo dia não volta, novos toques nela são ignorados (`Set` `gravando`). `alternarEtapa()` segue a mesma regra.
* [ ] **Step 4:** “Outras metas” em um `<details>` com o total de `faltamNoDia()`; dentro, `desenharAcoesDoDia()` de cada meta ativa. Continua aberto ao redesenhar.
* [ ] **Step 5 (verificar):** offline, marcar: a marca volta e aparece o aviso. Dois toques rápidos com a rede lenta do DevTools: uma linha em `marcacoes` e a contagem certa.
* [ ] **Step 6 (verificar):** voltar 3 dias e marcar: a contagem da semana daquele dia muda. O oitavo dia para trás não está disponível. Marcar uma ação de outra meta sem sair da tela.
* [ ] **Step 7:** commit `feat: track daily actions on the home page`.

### Task 8: Afirmações e check-in

**Files:** Modify: `index.html` (bloco afirmações; hoje; passo 4 do cadastro).

**Interfaces:**

- Consumes: `sequencia`, `checkins`, `reordenar`, `desenharPerguntas`.
- Produces: `desenharAfirmacoes(container, metaId)`, `fazerCheckin() → Promise<void>`.

* [ ] **Step 1:** editor de afirmações no segmento Identidade e no passo 4: adicionar, editar, excluir e reordenar. Contador “8 afirmações; sugestão de 10 a 15”. No passo 4, as respostas ficam à vista em um `<details>`.
* [ ] **Step 2:** cartão de check-in em Hoje, só quando `diaSelecionado === hojeDaMeta()`, com as afirmações, a sequência e “Reli hoje”. Depois de marcado, encolhe para uma linha com check. Sem afirmações, o convite da spec.
* [ ] **Step 3:** `fazerCheckin()` grava `{ data, meta_id }` com `upsert` e `ignoreDuplicates: true`, com a mesma proteção de falha e toque duplo da Task 7.
* [ ] **Step 4 (verificar):** o cadastro completo passa pelos quatro passos e termina em Hoje, se a meta for a principal, ou no detalhe. Fazer check-in, trocar a principal: a sequência continua e o cartão segue marcado.
* [ ] **Step 5:** commit `feat: add affirmations and daily check-in`.

### Task 9: Progresso

**Files:** Modify: `index.html` (bloco progresso).

**Interfaces:**

- Consumes: `constancia`, `resumoSemana`, `progressoNumero`, `tempoDaMeta`, `lerNumero`, `fmtNumero`, `buscarTudo`.
- Produces: `carregarProgresso(metaId)`, que mescla a view `marcacoes_semana` em `feitas` com a chave `"acaoId|semana"`; `desenharProgresso(container, metaId)`; `graficoSemanas(semanas) → string`; `graficoMedicoes(pontos, alvo) → string`.

* [ ] **Step 1:** quadro `.resumo` com Semana, Constância, Etapas e Tempo. Sem semana fechada: “Primeira semana em andamento”.
* [ ] **Step 2:** bloco do número, só se a meta tiver um: valor, porcentagem, “Registrar medição” (valor e data, até hoje) e histórico editável. `upsert` por `meta_id,data`. Com 100%: “Você chegou ao alvo” e “Concluir meta”.
* [ ] **Step 3:** anotações com data, da mais recente para a mais antiga; adicionar, editar e excluir com `confirmar()`.
* [ ] **Step 4:** gráficos em SVG: barras das últimas 12 semanas e linha das medições com o alvo tracejado. Cada um tem `role="img"` e `aria-label` com o resumo. Com menos de 2 medições, só o texto.
* [ ] **Step 5 (verificar):** com SQL, inserir 5 marcações de uma rotina 4x e 5 de uma diária na semana passada: constância 82%. Inserir mais de 1.000 marcações de teste: a constância continua correta. Apagar os dados de teste.
* [ ] **Step 6 (verificar):** meta de 90 para 80: registrar `86,5` mostra 35%; `abc` mostra erro e não grava. Pausar por SQL (parada de duas semanas) não reduz a constância.
* [ ] **Step 7:** commit `feat: add goal progress and history`.

### Task 10: Computador, documentos e publicação

**Files:** Modify: `index.html`, `README.md`, `CLAUDE.md`, `DESIGN.md`.

- [ ] **Step 1:** em 960 px ou mais: barra lateral; Hoje em duas colunas, com meta e check-in à esquerda e ações à direita; detalhe com até 760 px de largura.
- [ ] **Step 2:** registrar em `DESIGN.md` os componentes novos (`.meta-principal`, linha de ação, check-in, segmentos, gráficos) e em `CLAUDE.md` as decisões da spec. Atualizar *Features* no `README.md`.
- [ ] **Step 3:** percorrer todos os critérios de aceite da spec em 375 px e em 1280 px, com o console sem erros e os autotestes em `0 falhas`.
- [ ] **Step 4:** testar o corte das 4h mudando o relógio do computador para 1h30: marcações e check-in vão para o dia anterior.
- [ ] **Step 5:** entrar com outra conta: nenhuma meta aparece. Sair e voltar com a primeira: nada da outra conta fica na tela.
- [ ] **Step 6:** commit `docs: document Minhas Metas V1`.
- [ ] **Step 7 (Juliano):** criar o Worker `metas` ligado ao repositório, com `main` como produção; acrescentar o domínio e a URL de preview em *Redirect URLs*.
- [ ] **Step 8 (só com o pedido do Juliano):** push de `feature/v1`, pull request para `develop` e teste do login com Google na preview. Depois, merge em `main` com a mensagem `1.0.0`.
