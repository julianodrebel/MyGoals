# Minhas Metas

Personal goals web app: one single main goal always on the home page, other goals tracked below it, questions about the person who already reached the goal, an action plan, a daily check-in and progress. Works on phone and desktop, synced through Supabase.

Single `index.html` (HTML, CSS and an ES module), no build step. Backend is Supabase (Auth + Postgres with RLS), shared with the `gym`, `account`, `MyEnglish` and `MyFlashcards` apps; this app's tables live in the `metas` schema. Hosted on Cloudflare Workers static assets at `metas.julianodrebel.com.br`.

## Features

- **Today** (home page): always opens on the single main goal, with its number and days left, the daily check-in and today's actions. Other active goals are collapsed below it and can be tracked there too. Days up to one week back can be filled in. The day starts at 4 a.m. local time.
- **Goals**: any number of goals, at most one main goal per user (enforced by the database). Goals can be paused, completed, reactivated or deleted. Optional deadline and optional number (unit, starting value and target, going up or down).
- **New identity**: 15 fixed questions, per goal, about the person who already reached it. Answers are saved while typing.
- **Action plan**: routines (fixed weekdays or N times a week) and one-off steps (optional due date). A new frequency starts on the next Monday, so past weeks keep their result.
- **Affirmations and check-in**: a list per goal, reread once a day for the main goal, with a streak of days.
- **Progress**: this week, consistency over closed weeks (paused days do not count), steps, time, measurements with a chart, and dated notes.
- Sign in with e-mail/password or Google. There is no sign-up screen; accounts are created in the Supabase dashboard.

## Running locally

```bash
npx serve .        # or: python -m http.server 8000
```

Opening the file via `file://` does not work (ES modules). Self-tests of the pure functions run in the console when the URL has `?testes` (e.g. `http://localhost:3000/?testes`).

## Supabase setup

1. Run the script below in the SQL Editor (it is idempotent).
2. **Project Settings → API → Exposed schemas**: add `metas` next to the existing ones (`public`, `financas`, `english`, `flashcards`). Removing one of them breaks the app that uses it.
3. **Authentication → URL Configuration → Redirect URLs**: add `https://metas.julianodrebel.com.br`, the Worker preview URL and, for local Google sign-in, the local URL. Do not change the Site URL.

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

### Upgrading an existing database

Nothing yet. Schema changes made after the first deploy go here, inside `begin; … commit;`.
