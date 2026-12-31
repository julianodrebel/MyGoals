# Minhas Metas — detalhamento do sistema

28 de dez. de 2026 · @Juliano

## Resumo

O Minhas Metas é um app pessoal que abre sempre na sua meta principal e mostra o que fazer hoje para chegar nela. As outras metas também são acompanhadas, mas nunca disputam o destaque.

A ideia vem do vídeo da Bia Carreira: [Eu conquistei TODAS as minhas metas nos últimos 3 anos](https://www.youtube.com/watch?v=5QA3dUWxdhU). O sistema transforma os passos dela em telas e regras.

**Na V1:**

- Várias metas cadastradas e uma única principal, garantida pelo banco.
- 15 perguntas sobre a versão sua que já alcançou a meta, em cada meta.
- Plano de ação com rotinas (repetem) e etapas (uma vez só).
- Afirmações por meta e check-in diário na meta principal, com sequência de dias.
- Progresso por ações cumpridas, por um número da meta, pelo tempo até o prazo e por anotações.

**Depois da V1:** lembretes, instalar como app (PWA), sugestão de afirmações por IA, ajuda para escolher a meta principal (o exercício de circular três desejos) e exportação.

**Fora:** integração com academia, finanças, inglês e flashcards; metas compartilhadas ou modo leitura; submetas; uso sem internet.

**O que faria o sistema falhar, mesmo funcionando:** virar uma lista de tarefas com muitas metas do mesmo peso, ou exigir um cadastro tão longo que a meta nunca comece. Por isso a principal domina a tela, e só o título é obrigatório.

## Decisões

As sete primeiras são suas. As outras são propostas minhas e podem ser trocadas antes da implementação.

### Decididas por você em 28/12/2026

| # | Decisão | O que muda no sistema |
| --- | --- | --- |
| D1 | Uma única meta principal, sempre na página inicial | A tela Hoje abre nela; o banco recusa uma segunda |
| D2 | Dá para cadastrar outras metas | Aba Metas |
| D3 | As perguntas da nova identidade fazem parte do cadastro | Segundo passo do cadastro, com as 15 perguntas |
| D4 | Toda meta tem plano de ação, com rotinas e etapas | Dois tipos de ação, com regras próprias |
| D5 | As outras metas também são acompanhadas | As ações delas podem ser marcadas na tela Hoje, abaixo da principal |
| D6 | Quatro formas de progresso | Ações, número, tempo e anotações |
| D7 | Afirmações e check-in diário | Cartão de check-in na tela Hoje |

### Propostas para você conferir

| # | Proposta | Por quê |
| --- | --- | --- |
| P1 | Mesma stack dos seus outros apps, com schema próprio `metas` | Aproveita login, hospedagem e visual que você já mantém |
| P2 | Check-in só para a meta principal | Reler afirmações de várias metas todo dia dilui o foco |
| P3 | Outras metas aparecem recolhidas na tela Hoje, com a contagem de ações do dia | Continuam a um toque, sem competir com a principal |
| P4 | Só o título é obrigatório; perguntas, plano e afirmações podem ficar para depois | Um cadastro longo e obrigatório faria você adiar a meta |
| P5 | O dia começa às 4h, como no Flashcards | Marcar algo à 1h da manhã conta para o dia anterior |
| P6 | Marcação atrasada de até 7 dias; check-in só no próprio dia | Corrige esquecimentos sem inflar a sequência |
| P7 | Mudar a frequência de uma rotina vale a partir da próxima segunda-feira | As semanas passadas não mudam de resultado |
| P8 | Endereço `metas.julianodrebel.com.br`, repositório `MyGoals` e Worker `metas` | Segue o padrão dos outros |

### Caminhos considerados

| Caminho | A favor | Contra |
| --- | --- | --- |
| **App próprio no padrão dos seus (escolhido)** | Regras exatas, mesmo login, nada novo para manter | Precisa ser construído |
| Aba dentro de um app existente | Menos um site | Mistura assuntos e não tem página inicial própria, que é o centro do pedido |
| Planilha ou Notion | Pronto em uma tarde | Não garante uma única principal nem calcula semana, sequência e pausas do jeito descrito |

## Telas

O app tem duas abas, Hoje e Metas, e um botão para criar meta. O detalhe de cada meta reúne plano, identidade e progresso.

### Hoje (página inicial)

*Diagram: A meta principal ocupa o topo da tela Hoje (tela Hoje no celular · dados de exemplo)*

Hoje · ‹ ter, 5 de janeiro ›\
META PRINCIPAL · Chegar a 80 kg · 86 kg · 40% · Faltam 357 dias\
Minhas afirmações · 8 dias seguidos · Eu cuido da minha saúde todos os dias… · Reli hoje\
Ações de hoje · Semana: 3 de 11 · Treinar · 1 de 4 na semana · Registrar refeições · todos os dias\
Marcar nutricionista · próxima etapa · até 15/01\
Outras metas (2) · 3 ações hoje ⌄\
Hoje · Metas\
Sempre a principal\
Único bloco com destaque; tocar abre a meta\
Check-in diário\
Depois de marcado, o cartão encolhe\
Rotinas do dia\
Um toque marca, outro desmarca\
Etapa atrasada, de hoje ou a próxima\
Concluir grava a data\
Outras metas recolhidas\
Abrem aqui mesmo, para marcar

De cima para baixo:

1. **Cabeçalho:** data em uma pílula com ‹ ›, para marcar até 7 dias atrás, e menu da conta.
2. **Meta principal:** título em destaque, barra do número (se houver) e dias até o prazo (se houver). Tocar abre o detalhe.
3. **Check-in:** as afirmações, o botão “Reli hoje” e a sequência de dias. Depois de marcado, o cartão encolhe. Em data passada, ele não aparece.
4. **Ações de hoje:** rotinas do dia com botão de marcar. As de N vezes por semana mostram “1 de 4 na semana”.
5. **Etapas:** as atrasadas em vermelho, as que vencem hoje e, se não houver nenhuma, a próxima da ordem.
6. **Resumo da semana:** “3 de 11 ações”, só da meta principal.
7. **Outras metas:** seção recolhida com uma linha por meta e quantas ações faltam hoje. Ao abrir, dá para marcar. Contam as rotinas do dia sem marcação (as de N vezes, só enquanto a semana não estiver cumprida) e as etapas atrasadas ou de hoje.

| Situação | O que a tela mostra |
| --- | --- |
| Nenhuma meta cadastrada | “Qual é a sua meta?” e o botão “Criar meta principal” |
| Há metas ativas, mas nenhuma é principal | “Escolha sua meta principal”, com a lista das ativas e “Criar outra” |
| Só há metas pausadas ou concluídas | “Qual é a próxima meta?”, com “Criar meta principal” e atalho para Metas |
| A principal ainda não começou | “Começa em 4 dias”; ações escondidas, check-in liberado |
| Sem plano | “Monte o plano de ação”, com atalho |
| Sem afirmações | “Escreva suas afirmações”, com atalho; não dá para fazer check-in |
| Prazo vencido | “O prazo venceu há 3 dias”, com “Mudar prazo” e “Concluir meta” |

### Metas

- A principal vem primeiro, com selo. Depois as ativas, da mais próxima do prazo para a mais distante, com as sem prazo no fim. Pausadas e concluídas ficam em seções recolhidas.
- Cada linha mostra título, prazo, semana (“3 de 5”) e barra do número, se houver.
- Menu ⋯ da meta: Tornar principal (só nas ativas), Editar, Pausar ou Reativar, Concluir, Excluir.

### Cadastro de meta

São quatro passos. A meta é salva no primeiro, e cada passo seguinte tem “Continuar depois”.

| Passo | Campos |
| --- | --- |
| 1. Meta | Título (obrigatório); por que eu quero e mereço isso; início (hoje por padrão); prazo opcional, com atalhos de 6 e 12 meses; número opcional (unidade, valor inicial e alvo); “Tornar principal” |
| 2. Nova identidade | As 15 perguntas, um tema por tela, com contador de respondidas |
| 3. Plano de ação | Lista de rotinas e etapas, com “Adicionar rotina” e “Adicionar etapa” |
| 4. Afirmações | Uma por linha, com a sugestão de 10 a 15 e as respostas do passo 2 à vista para consulta |

“Tornar principal” já vem ligado quando não existe principal. Se existir, ligar pede a confirmação da troca.

### Detalhe da meta

Cabeçalho com título, motivo, situação e menu ⋯. Abaixo, três segmentos:

| Segmento | Mostra | Permite |
| --- | --- | --- |
| Plano | Rotinas com a semana atual e etapas com “2 de 5” | Adicionar, editar, reordenar, encerrar rotina, concluir etapa, excluir |
| Identidade | Respostas por tema e afirmações | Editar tudo, reordenar afirmações |
| Progresso | Semana e constância, número com histórico, tempo, anotações | Registrar medição, escrever anotação, corrigir e excluir as duas |

Meta pausada ou concluída abre só para leitura, com “Reativar”.

### Celular e computador

- Celular: barra de abas embaixo; os formulários usam o mesmo diálogo do Flashcards.
- A partir de 960 px: barra lateral; na tela Hoje, a meta e o check-in ficam à esquerda e as ações à direita.
- Cada tela tem endereço próprio (`#hoje`, `#metas`, `#meta/<id>/plano`), para o botão voltar do celular funcionar.

## Regras

### Meta principal e situação

- Existe no máximo uma principal, e ela precisa estar ativa.
- Tornar outra meta principal abre a confirmação: “Trocar a meta principal? *Título atual* volta para a lista, sem perder nada.”
- Não há ação para apenas retirar a principal. Ela muda por troca, ou fica vaga quando é pausada, concluída ou excluída.
- Quando a vaga abre, a tela Hoje pede a escolha da próxima. O app nunca escolhe sozinho.
- **Pausar** para as ações e a contagem. Os dias parados não derrubam a constância. O prazo não muda sozinho.
- **Concluir** pede confirmação, funciona mesmo sem atingir o alvo e guarda a data.
- **Reativar** devolve a meta à lista de ativas, sem torná-la principal.
- **Excluir** apaga respostas, plano, marcações, medições e anotações, com confirmação. Os check-ins ficam, para não quebrar a sequência.

### Perguntas da nova identidade

São fixas no código, iguais para todas as metas e todas opcionais. O texto da tela pode mudar; a chave não, porque é ela que liga a resposta à pergunta no banco.

| Tema | Chave | Pergunta na tela |
| --- | --- | --- |
| Fala | `fala_como` | Como essa pessoa fala? |
| Fala | `fala_palavras` | Que palavras ela usa e quais evita? |
| Fala | `fala_piadas` | Que tipo de piada ela não faz? |
| Fala | `fala_frases` | Que frases ela mais repete no dia a dia? |
| Pensamentos | `pensa_como` | Como ela pensa? |
| Pensamentos | `pensa_dominantes` | Quais pensamentos predominam na cabeça dela? |
| Pensamentos | `pensa_acordar` | O que vem à mente dela ao acordar? |
| Hábitos | `habitos_tem` | Que hábitos ela tem? |
| Hábitos | `habitos_dia` | Como é um dia comum dela? |
| Hábitos | `habitos_raros` | O que ela raramente faz? |
| Energia | `energia_como` | Como é a energia dela? |
| Energia | `energia_comporta` | Como ela se comporta? |
| Energia | `energia_sente` | Como ela se sente? |
| Dificuldades | `dificil_problemas` | Como ela reage a problemas e adversidades? |
| Dificuldades | `dificil_negativos` | Como ela lida com pensamentos e emoções negativas? |

- O tema Dificuldades mostra a dica: “Seja realista. Descreva como ela reage em um dia ruim, não uma pessoa que nunca tem dias ruins.”
- Cada resposta é salva ao sair do campo ou após 1 segundo sem digitar, com o aviso “Salvo”. Apagar o texto apaga a linha.
- Se falhar, o texto continua no campo, com “Não salvou. Tentar de novo”.

### Plano de ação: rotinas

- Uma rotina tem **dias fixos** (por exemplo, segunda, quarta e sexta; todos os dias = os sete) ou **N vezes por semana**, de 1 a 7.
- A semana vai de segunda a domingo. Cada rotina aceita uma marcação por dia. Tocar de novo desmarca.
- Dias fixos: aparece só nos dias escolhidos. N vezes: aparece todos os dias, inclusive depois de cumprida, com “4 de 4” em verde.
- Uma rotina vale do seu início até o seu fim, nunca antes do início da meta nem nos dias em que a meta está parada.
- **Mudar o título** altera no lugar.
- **Mudar a frequência** vale a partir da próxima segunda-feira. O app encerra a versão atual no domingo e cria outra. Na lista aparece uma linha só: “4x por semana, muda para 5x em 11/01”. Se a rotina começou hoje e não tem marcações, muda na hora.
- **Encerrar** grava o fim como hoje e mantém o histórico. **Excluir** apaga também as marcações, com aviso. Com uma troca de frequência pendente, encerrar também apaga a versão futura, e excluir apaga as duas.

### Plano de ação: etapas

- Uma etapa tem título, ordem e prazo opcional. Concluir grava a data selecionada na tela Hoje; dá para desfazer.
- Etapa atrasada é a não concluída com prazo anterior a hoje.
- Concluir todas as etapas não conclui a meta.

### Afirmações e check-in

- As afirmações são da meta. O app sugere de 10 a 15, mas aceita qualquer quantidade.
- Há um check-in por dia, ligado à principal daquele momento. Trocar de principal não zera a sequência.
- A sequência conta os dias seguidos até hoje. Se hoje ainda não foi marcado, conta até ontem.

### Progresso

| Indicador | Cálculo | Exemplo |
| --- | --- | --- |
| Semana | Soma do feito ÷ soma do esperado, com o feito de cada rotina limitado ao esperado dela | Treinar 5 de 4 e registrar refeições 5 de 7 = 9 de 11 |
| Constância | A mesma conta, somando só as semanas já fechadas desde a primeira rotina | 9 de 11 = 82% |
| Etapas | Concluídas ÷ total | 2 de 5 |
| Número | (atual − inicial) ÷ (alvo − inicial), entre 0% e 100%; serve para subir ou descer | De 90 kg para 80 kg, hoje com 86 kg = 40% |
| Tempo | Dias passados e dias que faltam | 8 passados, 357 restantes |

- **Esperado na semana:** nos dias fixos, quantos deles são válidos; em N vezes, o menor valor entre N e os dias válidos. Uma rotina de 4x criada no sábado espera 2 na primeira semana.
- Antes da primeira semana fechada, a constância mostra “Primeira semana em andamento”.
- O valor atual é o da medição com a data mais recente; sem medições, é o inicial. Há uma medição por dia, e registrar outra no mesmo dia substitui.
- Chegar a 100% no número mostra “Você chegou ao alvo”, com o botão “Concluir meta”.
- O histórico tem dois gráficos: barras da constância nas últimas 12 semanas e linha das medições, com o alvo tracejado.

## Banco de dados

São nove tabelas no schema `metas`, com a tabela `metas` no centro: excluir uma meta apaga tudo o que é dela, menos os check-ins.

| Tabela | Uma linha por | Observação |
| --- | --- | --- |
| `metas` | Meta | Guarda `principal`, situação, datas e o número opcional |
| `respostas` | Pergunta respondida de uma meta | Chave: meta + pergunta |
| `afirmacoes` | Afirmação | Ordenada por `posicao` |
| `acoes` | Rotina ou etapa | `substitui_id` liga a versão nova de uma rotina à anterior |
| `marcacoes` | Rotina feita em um dia | Marcar insere, desmarcar apaga |
| `paradas` | Período em que a meta ficou pausada ou concluída | `fim` é o dia da retomada; vazio = ainda parada |
| `checkins` | Dia com check-in | Chave: usuário + dia |
| `medicoes` | Valor do número em um dia | Chave: meta + dia |
| `anotacoes` | Anotação de evolução | Texto com data |

Três operações mexem em mais de uma linha e por isso são funções do banco, que gravam tudo ou nada:

| Função | Quando o app chama |
| --- | --- |
| `definir_principal(p_meta_id)` | Ao tornar uma meta principal |
| `mudar_status(p_meta_id, p_status, p_hoje)` | Ao pausar, concluir ou reativar |
| `trocar_frequencia(p_acao_id, p_dias, p_vezes, p_hoje)` | Ao mudar a frequência de uma rotina; com troca pendente, recebe o id da versão futura |

`p_hoje` vem do app porque o banco usa o horário UTC, que à noite já está no dia seguinte.

### SQL completo

Este script foi executado em um Postgres de teste, com um usuário simulado. Passaram os testes de principal única, troca, pausa, frequência, isolamento entre usuários e exclusão em cascata. O script pode ser rodado mais de uma vez. Falta rodar no seu Supabase.

```sql
create schema if not exists metas;
grant usage on schema metas to authenticated;

create table if not exists metas.metas (
  id            uuid primary key default gen_random_uuid(),
  user_id       uuid not null default auth.uid() references auth.users (id) on delete cascade,
  titulo        text not null check (btrim(titulo) <> ''),
  motivo        text,
  principal     boolean not null default false,
  status        text not null default 'ativa' check (status in ('ativa', 'pausada', 'concluida')),
  inicio        date not null,
  prazo         date,
  unidade       text,
  valor_inicial numeric(14,2),
  valor_alvo    numeric(14,2),
  concluida_em  date,
  created_at    timestamptz not null default now(),
  check (prazo is null or prazo > inicio),
  check (not principal or status = 'ativa'),
  check ((status = 'concluida') = (concluida_em is not null)),
  check (num_nulls(unidade, valor_inicial, valor_alvo) in (0, 3)),
  check (valor_inicial <> valor_alvo)
);
-- a regra central: no máximo uma principal por usuário
create unique index if not exists metas_uma_principal on metas.metas (user_id) where principal;

create table if not exists metas.respostas (
  meta_id    uuid not null references metas.metas (id) on delete cascade,
  user_id    uuid not null default auth.uid() references auth.users (id) on delete cascade,
  pergunta   text not null,
  resposta   text not null,
  updated_at timestamptz not null default now(),
  primary key (meta_id, pergunta)
);

create table if not exists metas.afirmacoes (
  id         uuid primary key default gen_random_uuid(),
  user_id    uuid not null default auth.uid() references auth.users (id) on delete cascade,
  meta_id    uuid not null references metas.metas (id) on delete cascade,
  texto      text not null check (btrim(texto) <> ''),
  posicao    integer not null default 0,
  created_at timestamptz not null default now()
);
create index if not exists afirmacoes_meta on metas.afirmacoes (meta_id, posicao);

create table if not exists metas.acoes (
  id           uuid primary key default gen_random_uuid(),
  user_id      uuid not null default auth.uid() references auth.users (id) on delete cascade,
  meta_id      uuid not null references metas.metas (id) on delete cascade,
  tipo         text not null check (tipo in ('rotina', 'etapa')),
  titulo       text not null check (btrim(titulo) <> ''),
  posicao      integer not null default 0,
  -- rotina: ou dias fixos (1 = segunda … 7 = domingo) ou N vezes por semana
  dias_semana  smallint[] check (dias_semana <@ '{1,2,3,4,5,6,7}'::smallint[] and cardinality(dias_semana) > 0),
  vezes_semana smallint check (vezes_semana between 1 and 7),
  inicio       date,
  fim          date,
  substitui_id uuid unique references metas.acoes (id) on delete set null,
  -- etapa: prazo opcional e dia em que foi concluída
  prazo        date,
  concluida_em date,
  created_at   timestamptz not null default now(),
  check (
    (tipo = 'rotina' and num_nonnulls(dias_semana, vezes_semana) = 1 and inicio is not null
      and prazo is null and concluida_em is null)
    or
    (tipo = 'etapa' and num_nonnulls(dias_semana, vezes_semana, inicio, fim, substitui_id) = 0)
  )
);
create index if not exists acoes_meta on metas.acoes (meta_id, posicao);

create table if not exists metas.marcacoes (
  acao_id    uuid not null references metas.acoes (id) on delete cascade,
  data       date not null,
  user_id    uuid not null default auth.uid() references auth.users (id) on delete cascade,
  created_at timestamptz not null default now(),
  primary key (acao_id, data)
);
create index if not exists marcacoes_usuario_data on metas.marcacoes (user_id, data);

create table if not exists metas.paradas (
  id      uuid primary key default gen_random_uuid(),
  user_id uuid not null default auth.uid() references auth.users (id) on delete cascade,
  meta_id uuid not null references metas.metas (id) on delete cascade,
  inicio  date not null,
  fim     date check (fim >= inicio)   -- dia da retomada; vazio = ainda parada
);
create unique index if not exists paradas_uma_aberta on metas.paradas (meta_id) where fim is null;

create table if not exists metas.checkins (
  user_id    uuid not null default auth.uid() references auth.users (id) on delete cascade,
  data       date not null,
  meta_id    uuid references metas.metas (id) on delete set null,
  created_at timestamptz not null default now(),
  primary key (user_id, data)
);

create table if not exists metas.medicoes (
  meta_id    uuid not null references metas.metas (id) on delete cascade,
  data       date not null,
  user_id    uuid not null default auth.uid() references auth.users (id) on delete cascade,
  valor      numeric(14,2) not null,
  created_at timestamptz not null default now(),
  primary key (meta_id, data)
);

create table if not exists metas.anotacoes (
  id         uuid primary key default gen_random_uuid(),
  user_id    uuid not null default auth.uid() references auth.users (id) on delete cascade,
  meta_id    uuid not null references metas.metas (id) on delete cascade,
  data       date not null,
  texto      text not null check (btrim(texto) <> ''),
  created_at timestamptz not null default now()
);
create index if not exists anotacoes_meta on metas.anotacoes (meta_id, data desc);

-- RLS, policy e grant iguais para as nove tabelas
do $$
declare t text;
begin
  foreach t in array array['metas','respostas','afirmacoes','acoes','marcacoes',
                           'paradas','checkins','medicoes','anotacoes'] loop
    execute format('alter table metas.%I enable row level security', t);
    execute format('drop policy if exists "só o dono" on metas.%I', t);
    execute format('create policy "só o dono" on metas.%I for all to authenticated
                    using (user_id = (select auth.uid()))
                    with check (user_id = (select auth.uid()))', t);
    execute format('grant select, insert, update, delete on metas.%I to authenticated', t);
  end loop;
end $$;

-- marcações somadas por semana (segunda-feira), para não baixar uma linha por dia
create or replace view metas.marcacoes_semana with (security_invoker = true) as
select a.meta_id, m.acao_id, date_trunc('week', m.data::timestamp)::date as semana, count(*)::int as feitas
from metas.marcacoes m
join metas.acoes a on a.id = m.acao_id
group by 1, 2, 3;
grant select on metas.marcacoes_semana to authenticated;

-- troca a principal em uma única transação
create or replace function metas.definir_principal(p_meta_id uuid)
returns void language plpgsql security invoker set search_path = '' as $$
begin
  update metas.metas set principal = false
   where user_id = auth.uid() and principal and id <> p_meta_id;
  update metas.metas set principal = true
   where id = p_meta_id and status = 'ativa';
  if not found then
    raise exception 'meta inexistente ou não ativa';
  end if;
end $$;

-- pausar, concluir ou reativar; quem sai de 'ativa' deixa de ser principal
create or replace function metas.mudar_status(p_meta_id uuid, p_status text, p_hoje date)
returns void language plpgsql security invoker set search_path = '' as $$
begin
  update metas.metas
     set status = p_status,
         principal = principal and p_status = 'ativa',
         concluida_em = case when p_status = 'concluida' then p_hoje end
   where id = p_meta_id;
  if not found then
    raise exception 'meta inexistente';
  end if;
  if p_status = 'ativa' then
    update metas.paradas set fim = greatest(p_hoje, inicio)
     where meta_id = p_meta_id and fim is null;
  else
    insert into metas.paradas (meta_id, inicio) values (p_meta_id, p_hoje)
    on conflict (meta_id) where fim is null do nothing;
  end if;
end $$;

-- nova frequência vale a partir da próxima segunda, sem alterar as semanas passadas
create or replace function metas.trocar_frequencia(p_acao_id uuid, p_dias smallint[], p_vezes smallint, p_hoje date)
returns uuid language plpgsql security invoker set search_path = '' as $$
declare
  a metas.acoes;
  v_segunda date := date_trunc('week', p_hoje::timestamp)::date + 7;
  v_id uuid;
begin
  select * into a from metas.acoes where id = p_acao_id and tipo = 'rotina' for update;
  if not found then
    raise exception 'rotina inexistente';
  end if;
  if not exists (select 1 from metas.marcacoes where acao_id = a.id)
     and (a.inicio >= p_hoje) then
    update metas.acoes set dias_semana = p_dias, vezes_semana = p_vezes where id = a.id;
    return a.id;
  end if;
  update metas.acoes set fim = v_segunda - 1 where id = a.id;
  insert into metas.acoes (meta_id, tipo, titulo, posicao, dias_semana, vezes_semana, inicio, substitui_id)
  values (a.meta_id, 'rotina', a.titulo, a.posicao, p_dias, p_vezes, v_segunda, a.id)
  returning id into v_id;
  return v_id;
end $$;

revoke execute on all functions in schema metas from public;
grant execute on all functions in schema metas to authenticated;
```

## Código, hospedagem e configuração

O projeto copia a estrutura do `MyFlashcards`, o seu app mais recente, e não acrescenta nenhuma biblioteca. As convenções abaixo foram conferidas no `index.html`, no `CLAUDE.md` e no `DESIGN.md` dele em 29/12/2026.

### Projeto

- Repositório `MyGoals`, já criado no GitHub e clonado em `C:\Fontes\MyGoals`. O app se chama Minhas Metas.
- Arquivos: `index.html`, `README.md` (em inglês, com o SQL), `CLAUDE.md`, `DESIGN.md`, `wrangler.jsonc`, `.assetsignore`, `.gitignore` e `docs/superpowers/` com este detalhamento e o plano.
- Tudo em um único `index.html`, sem build nem `package.json`. A única biblioteca é a `supabase-js` v2, pelo jsDelivr.
- Cloudflare Worker `metas` com assets estáticos: `main` é produção e as outras branches geram preview.
- Git como no `MyFlashcards`: `develop` para integração, trabalho em `feature/v1`, commits em inglês no formato Conventional Commits. Push é deploy.
- Login com e-mail e senha ou Google, sem tela de criar conta.

### Código

- Nomes em português: `carregarX()` busca, `desenharX()` renderiza. `esc()` em todo texto vindo do usuário e `aviso()` para retorno.
- Colunas do banco também em português, como no Minhas Finanças. O Flashcards usa inglês; aqui o português evita traduzir os termos entre a tela e o banco.
- Cliente com `{ db: { schema: 'metas' } }`; funções do banco por `supabase.rpc()`.
- `user_id` nunca é enviado pelo app.
- `hojeDaMeta()` devolve o dia local já com o corte das 4h. Todo “hoje” passa por ela; nunca usar `toISOString()` para descobrir o dia.
- As perguntas ficam na constante `PERGUNTAS`, com tema, chave e texto.
- Os cálculos ficam em um bloco marcado, `// ---------- cálculos ----------`, sem acesso à tela nem ao banco. São testados pelos autotestes, que rodam ao abrir o app com `?testes` na URL.
- Formulários e confirmações usam `<dialog class="dialogo">`, como no Flashcards.
- Gráficos em SVG puro.

### Carregamento e erros

- Ao abrir: metas, ações, paradas, afirmações da principal, marcações dos últimos 14 dias e os 400 check-ins mais recentes. O restante carrega ao abrir o detalhe.
- A constância usa a view `marcacoes_semana`. O Supabase devolve no máximo 1.000 linhas por consulta no padrão, então somar marcações diárias no navegador daria resultado errado depois de alguns meses, sem aviso.
- Marcar uma ação muda a tela na hora. Se a gravação falhar, a marca volta e aparece um aviso.
- Ao voltar para o app, ele recarrega os dados, para refletir o que foi feito em outro aparelho.
- Se outro aparelho já tiver definido uma principal (erro 23505), recarregar e avisar.

### Visual

- Mesmos tokens do `DESIGN.md`: tema escuro, Barlow e Barlow Condensed, laranja para o que fazer agora, verde para o que foi feito, vermelho para atraso.
- A meta principal é o único bloco com título grande e destaque laranja na tela Hoje.
- Áreas de toque com pelo menos 44 px. Marcado e atrasado usam também ícone ou texto, não só cor.

### Configuração, uma vez

- [ ] Rodar o SQL no SQL Editor do Supabase.
- [ ] Em *Exposed schemas*, acrescentar `metas` e manter todos os que já estão na lista. Tirar um deles derruba o app correspondente.
- [ ] Abrir um dos outros apps logo depois, para confirmar que continua funcionando.
- [ ] Em *Redirect URLs*, acrescentar `https://metas.julianodrebel.com.br` e a URL de preview do Worker.
- [ ] Criar o Worker ligado ao repositório e ao domínio próprio.

## Implementação

São cinco fases, e ao fim da terceira você já consegue usar o sistema no dia a dia.

1. **Base.** Repositório, Worker, SQL, login, abas vazias e os documentos do projeto.
2. **Metas e identidade.** Cadastro (passos 1 e 2), aba Metas, meta principal, pausar, concluir, reativar e excluir; a tela Hoje mostra a principal e os estados vazios.
3. **Plano de ação.** Rotinas e etapas, passo 3 do cadastro, marcação na tela Hoje, outras metas recolhidas e resumo da semana.
4. **Afirmações e check-in.** Passo 4 do cadastro, cartão de check-in e sequência.
5. **Progresso e publicação.** Constância, número, tempo, anotações, gráficos, layout de computador, domínio e versão 1.0.0.

### Critérios de aceite

**Meta principal**

- [ ] Abrir o app sempre mostra a principal, sem nenhum toque.
- [ ] Trocar a principal deixa exatamente uma, mesmo com o app aberto em dois aparelhos.
- [ ] Concluir, pausar ou excluir a principal leva ao estado vazio correto da tela Hoje.

**Identidade**

- [ ] Dá para salvar uma meta só com o título e responder as perguntas outro dia.
- [ ] Fechar o app no meio das perguntas não perde as já salvas.

**Plano de ação**

- [ ] Rotina de segunda, quarta e sexta não aparece na terça.
- [ ] Marcar e desmarcar atualiza a contagem da semana na hora.
- [ ] Mudar a frequência não altera o resultado de semanas passadas.
- [ ] Pausar uma meta por duas semanas não reduz a constância.
- [ ] As ações das outras metas podem ser marcadas sem sair da tela Hoje.

**Check-in e progresso**

- [ ] À 1h da manhã, marcações e check-in contam para o dia anterior.
- [ ] Trocar a principal não zera a sequência.
- [ ] Um número que precisa diminuir, como o peso, avança corretamente.

**Geral**

- [ ] Outro usuário logado não vê nenhuma meta sua.
- [ ] As telas funcionam em 375 px e em 960 px ou mais.

### Casos de teste dos cálculos

Esses resultados foram conferidos com uma versão de teste das fórmulas. A semana usada é a de 28/12/2026 a 03/01/2027.

| Caso | Resultado |
| --- | --- |
| Rotina 4x por semana, criada na segunda | Espera 4 |
| Rotina 4x por semana, criada no sábado (02/01) | Espera 2 |
| Rotina de segunda, quarta e sexta, criada na quarta (30/12) | Espera 2 |
| Rotina diária, meta pausada em 30/12 e reativada em 02/01 | Espera 4 |
| Rotina 4x por semana, meta com início na sexta (01/01) | Espera 3 |
| 4x feita 5 vezes e diária feita 5 vezes | Semana 9 de 11; constância 82% |
| De 90 para 80, atual 86 | 40% |
| De 90 para 80, atual 92 | 0% |
| De 0 para 10.000, atual 12.000 | 100% |
| Agora são 1h30 de 29/12 | O dia é 28/12 |
| Check-ins em 26 e 27/12, hoje 28/12 sem marcar | Sequência de 2 dias |
