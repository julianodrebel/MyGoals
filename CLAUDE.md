# Minhas Metas

App web pessoal de metas: uma única meta principal na página inicial, outras metas acompanhadas abaixo dela, 15 perguntas sobre a versão da pessoa que já chegou lá, plano de ação, check-in diário e progresso. Uso pessoal, mobile-first, no celular e no computador.

Segue o padrão dos outros apps (`gym`, `account`, `MyEnglish`, `MyFlashcards`): mesma stack, mesmas convenções, mesmo design e o mesmo projeto Supabase. **Não há integração com nenhum deles.**

- **Tudo está em `index.html`**: HTML, CSS e JavaScript (ES module). Não tem build, bundler, `package.json` nem código de servidor.
- **Backend:** Supabase (Auth com e-mail/senha e Google, Postgres com RLS), acessado do navegador pelo `supabase-js` v2, a única biblioteca. O projeto Supabase é compartilhado; as tabelas deste app ficam no schema **`metas`**.
- **Hospedagem:** Cloudflare Workers servindo arquivos estáticos, domínio `metas.julianodrebel.com.br`. O deploy é automático pelo push para o GitHub.
- O **design** está em `DESIGN.md`. Leia antes de qualquer mudança visual.
- Detalhamento e plano da V1: `docs/superpowers/specs/2026-12-28-minhas-metas-v1-design.md` e `docs/superpowers/plans/2026-12-29-minhas-metas-v1.md`.

## Comandos

```bash
npx serve .                 # rodar local (ou: python -m http.server 8000)
git switch develop          # base para qualquer trabalho novo
```

- Não existem testes com framework, lint nem formatter. Para validar, sirva o app e teste no navegador em ~375 px e em 960 px ou mais, com o console sem erros.
- **Autotestes:** abrir com `?testes` na URL roda os testes das funções puras e imprime `autotestes: N ok, M falhas` no console. Função pura nova ganha teste no bloco `// ---------- autotestes ----------`.
- `file://` não funciona (ES modules).

## Estrutura do `index.html`

Localize a seção com busca (`grep -n`) e leia só o trecho necessário.

1. **`<style>`**: tokens em `:root`, blocos `/* ---------- nome ---------- */` e, no fim, `@media (min-width: 960px)`.
2. **Markup**: `#tela-login` e `#tela-app`, com `nav.tabbar` (Hoje e Metas) e as telas `#aba-hoje`, `#aba-metas`, `#aba-meta` (detalhe) e `#aba-cadastro` (passos 2 a 4). Os `<dialog>` ficam no fim de `#tela-app`.
3. **`<script type="module">`**, blocos `// ---------- nome ----------`: utilidades, cálculos, autenticação, rotas, dados, metas (lista), editor de meta, hoje, detalhe da meta, identidade, plano de ação, afirmações, progresso, cadastro, autotestes.

## Convenções de código

- **Nomes em português**, inclusive as tabelas e colunas do banco. 2 espaços, aspas simples, ponto e vírgula.
- **`carregarX()`** busca do Supabase; **`desenharX()`** renderiza a partir do estado. O estado fica em `let` no módulo, e **toda variável com dados da pessoa entra em `limparEstado()`** (ou em `zerarDados()`, que ele chama).
- Renderização com template string e `innerHTML`. **Todo texto digitado pela pessoa passa por `esc()`.**
- Listas dinâmicas usam delegação de eventos com `data-*`. Menus ⋯ são feitos por `htmlMenu()`.
- Depois de gravar por formulário: `recarregar()`. Marcações (rotina, etapa, check-in) usam `gravarOtimista()`: a tela muda antes, volta atrás se falhar e ignora outro toque enquanto grava.
- Consultas do `supabase-js` rodam **a cada `await`**. Para guardar uma e esperar em dois lugares, transforme em promessa antes (como em `gravarOtimista()`).
- O PostgREST devolve no máximo 1000 linhas: listas que podem crescer usam `buscarTudo()`, sempre com uma ordem que não empata.
- Feedback: `aviso(msg)` / `aviso(msg, true)`; erros começam com "Não foi possível …". Confirmações com `await confirmar({ titulo, texto, acao, perigo })`. Nada de `alert()` ou `confirm()`.
- **Datas:** um dia é sempre o texto `AAAA-MM-DD`. Todo "hoje" vem de `hojeDaMeta()`, que vira às 4h. Contas entre dias com `somarDias()` e `diffDias()`. **Nunca `toISOString()` sobre a hora atual para obter um dia.**
- **Não adicione dependências, build nem divida o arquivo** sem combinar antes.

## Banco de dados (Supabase)

Schema **`metas`**. O script completo e idempotente está no `README.md`.

| Tabela | Conteúdo |
| --- | --- |
| `metas` | `titulo`, `motivo`, `principal`, `status` (`ativa`, `pausada`, `concluida`), `inicio`, `prazo`, `unidade` + `valor_inicial` + `valor_alvo` (os três ou nenhum), `concluida_em` |
| `respostas` | Uma por pergunta: `meta_id`, `pergunta` (chave de `PERGUNTAS`), `resposta` |
| `afirmacoes` | `texto`, `posicao` |
| `acoes` | `tipo` `rotina` (`dias_semana` ou `vezes_semana`, `inicio`, `fim`, `substitui_id`) ou `etapa` (`prazo`, `concluida_em`) |
| `marcacoes` | Rotina feita em um dia: `acao_id`, `data` |
| `paradas` | Período pausada ou concluída: `inicio`, `fim` (dia da retomada; vazio = ainda parada) |
| `checkins` | Um por dia: `data`, `meta_id` |
| `medicoes` | Um valor por dia: `data`, `valor` |
| `anotacoes` | `data`, `texto` |

- View `marcacoes_semana`: marcações somadas por semana, base da constância.
- Funções (`security invoker`): `definir_principal`, `mudar_status` e `trocar_frequencia`. Use-as; não altere `principal` ou `status` por `update` direto.
- O índice único `metas_uma_principal` impede duas principais. O erro `23505` ao criar uma meta quer dizer que outro aparelho já definiu uma.
- `user_id` tem default `auth.uid()`: **não envie nos inserts**. Nunca use a chave `service_role`. Nada para `anon`.
- Em *Exposed schemas*, `metas` fica junto com `public`, `financas`, `english` e `flashcards`. Tirar um deles derruba o app correspondente.
- **Ao mudar o schema:** atualize o script no `README.md`, adicione a migração em *Upgrading an existing database* e lembre o usuário de rodar o SQL **antes** de publicar.

### Decisões

- **Uma principal ou nenhuma.** Quando ela é pausada, concluída ou excluída, Hoje pede a escolha da próxima; o app nunca escolhe sozinho.
- **A chave de uma pergunta nunca muda**; o texto pode mudar.
- **Mudar a frequência cria outra versão** da rotina, ligada por `substitui_id`, a partir da próxima segunda. `agruparRotinas()` junta as versões em uma linha. Voltar à frequência atual cancela a troca.
- **Semana de segunda a domingo.** O feito de cada rotina é limitado ao esperado dela. A constância soma só semanas fechadas, e dias parados não contam.
- **Check-in só da principal e só no dia.** Rotinas e etapas podem ser marcadas até 7 dias atrás. O dia escolhido fica como distância (`diasAtras`), para acompanhar a virada do dia.
- **Respostas da identidade** são gravadas 1 s depois da última tecla, ao sair do campo e antes de trocar de tela. Se falhar, a tela pergunta "Sair sem salvar?".
- **O `#` da URL** pode ser a sessão que o Google devolve: `aplicarRota()` não faz nada sem usuário logado, e `lerRota()` devolve `null` para o que não é tela do app.
- **Carregamento e escrita juntos:** `carregarTudo()` espera as marcações em andamento e lê de novo se algo foi marcado durante a leitura. Quando duas leituras se cruzam, só vale a mais recente.
- **Constância:** `feitas` tem só as marcações recentes; as semanas antigas ficam em `historico`. Use `feitasDa(metaId)` para juntar as duas.
- **A tela pode ser redesenhada enquanto a pessoa escreve.** Campos fora de diálogo precisam de `data-foco` e do texto guardado no estado (`rascunhos`, `respostas`).
- **Editar uma linha** usa `alterar()`, que avisa se ela foi excluída em outro aparelho. Erros passam por `motivo()`.

## Git e fluxo de trabalho

- `main` é produção. `develop` é integração. Trabalho novo sai de `develop` em uma branch de feature e volta por pull request.
- Release: merge de `develop` em `main` com a versão como mensagem (`1.0.0`, `1.0.1`…).
- **Push é deploy.** Mudanças de schema precisam estar aplicadas no Supabase antes do push.
- Mensagens de commit em **inglês**, no formato Conventional Commits, **sem linha de coautoria** (`Co-Authored-By`).
- Só faça commit, push ou merge quando o usuário pedir.
- `.superpowers/` e `client_secret*.json` ficam fora do repositório.

## Documentação

- `README.md` em **inglês**: ao criar ou mudar uma funcionalidade, atualize *Features*.
- `DESIGN.md` é a referência visual. Decisões importantes vão para este arquivo.

## Pontos de atenção

- `onAuthStateChange` chama `mostrarTela` dentro de `setTimeout`, como a documentação do Supabase recomenda. Não remova.
- O diretório de assets é a raiz do repositório. O `.assetsignore` deixa só o `index.html` ir para o site.
