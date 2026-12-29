# Design — Minhas Metas

Referência visual do app. O design é o mesmo de `gym`, `account`, `MyEnglish` e `MyFlashcards`: mesmos tokens, fontes e componentes. Todo o CSS está no `<style>` de `index.html`. Se surgir um padrão novo, atualize este arquivo.

## Princípios

1. **Uma meta manda na tela.** A principal é o único bloco com título grande e fundo laranja em Hoje. As outras metas ficam recolhidas.
2. **Abrir, ver o que falta hoje, marcar.** Nada obrigatório além do título da meta.
3. **Mobile-first.** O desktop é uma adaptação dentro de um único breakpoint (`min-width: 960px`).
4. **Tema escuro, sempre.** Não existe tema claro.
5. **Os números usam a fonte condensada** e algarismos tabulares.

## Cores

Use sempre as variáveis. **Não escreva hex novo no CSS.** Se faltar uma cor, crie um token em `:root`. Os tokens são os mesmos do `account`:

| Grupo | Tokens |
| --- | --- |
| Superfícies | `--bg` `#0E0F11`, `--superficie` `#17191C`, `--superficie-2` `#202328`, `--nav` `#141619`, `--lateral` `#111316` |
| Bordas | `--borda-suave` `#22252A`, `--borda` `#2A2E34`, `--borda-forte` `#3A3F47`, `--lateral-borda` `#1E2125` |
| Texto | `--texto` `#F2F3F5`, `--texto-2` `#C9CDD3`, `--suave` `#9BA1AA`, `--apagado` `#6B717A` |
| Destaque | `--destaque` `#FF6A3D`, `--destaque-hover` `#FF7D55`, `--destaque-tinta` `#1B0D06`, `--destaque-fundo` `#2A1A13` |
| Semânticas | `--ok` `#4CC38A`, `--ok-fundo`, `--desce` `#FF8A63`, `--erro` `#E5484D` |
| Véu | `--veu` `rgba(0, 0, 0, .6)`: fundo atrás de diálogo modal (`::backdrop`) |

**Regra:** laranja indica foco e o que fazer agora, verde o que já foi feito, `--desce` o que pede atenção (prazo vencido, resposta não salva, dia passado), `--erro` atraso de etapa e ação destrutiva. Não troque esses papéis.

## Tipografia

`--fonte` (Barlow 400–700) para texto; `--fonte-titulo` (Barlow Condensed 500–700) para títulos, botão primário e números. Base `16px / 1.45`. **Inputs nunca abaixo de 16px.**

| Elemento | Tamanho |
| --- | --- |
| Título de página e da meta principal | 34px |
| Título de estado vazio, do cadastro e valor de estatística | 30px |
| Título do detalhe | 28px |
| Título de diálogo | 26px |
| Botão primário | 20px (22px no `.grande`) |
| Texto padrão | 16px |
| Sobretítulo (`.sobretitulo`) e legendas | 13–15px |

## Espaçamento, raios e tamanhos

- **Espaçamento:** escala `4 · 8 · 12 · 16 · 20 · 24`. Margem lateral de **16px** no celular e **40px** no desktop.
- **Raios:** `--raio-p` 12px (inputs, itens da barra lateral), 14px (botões), `--raio` 16px (estatísticas, botão largo), 20px (`.cartao`), metade da altura (chips, selo, avatar, círculo de marcar).
- **Alvos de toque:** 44px no mínimo; 48px em inputs e botões; 56px em botão primário grande e botão largo.

## Layout

| | Celular (< 960px) | Desktop (≥ 960px) |
| --- | --- | --- |
| Navegação | `.tabbar` embaixo, 2 abas (*Hoje*, *Metas*) | Barra lateral de 248px |
| Hoje | Uma coluna: meta, check-in, ações, outras metas | Duas colunas: meta e check-in; ações e outras metas |
| Metas, detalhe e cadastro | Coluna de até 640px | Até 760px |

## Componentes

Reutilize antes de criar. `.botao`, `.icone`, `.cartao`, `.dialogo`, `.stat`, `.menu-conta` e `#aviso` têm o mesmo CSS do `MyFlashcards`.

| Classe | O que é | Observações |
| --- | --- | --- |
| `.meta-principal` | Bloco da meta principal, um link para o detalhe | Só um na tela, só em Hoje |
| `.seletor-dia` | Pílula com ‹ dia › | Até 7 dias atrás; `.outro-dia` avisa que o dia não é hoje |
| `.convite` | Pede uma decisão ou o próximo passo | `.atraso` para prazo vencido |
| `.checkin` | Afirmações e "Reli hoje" | `.feito` encolhe para uma faixa verde |
| `.linha-acao` + `.marcar` | Rotina (quadrado) ou etapa (`.redondo`) | Estado em `aria-pressed`; atraso também em texto |
| `.linha-meta` | Meta na lista: selo, título, resumo, barra e menu | |
| `.barra` | Progresso do número | `.completa` fica verde |
| `.segmentos` | Plano, Identidade, Progresso | Links com `aria-current` |
| `.recolhida` | `<details>` para o que é secundário | Continua aberta ao redesenhar |
| `.escolha-modo`, `.dias-semana` | Escolhas no diálogo da rotina | `aria-pressed` |
| `.estado-salvo` | "Salvo" ou "Não salvou. Tentar de novo" | `aria-live="polite"` |
| `.grafico` | SVG puro, `role="img"` com resumo no `aria-label` | Verde para o feito, tracejado para o alvo, até 480px de largura |

## Ícones

- SVG inline, `viewBox="0 0 24 24"`, `fill="none"`, `stroke="currentColor"`, `stroke-linecap/linejoin="round"`, `stroke-width` entre 2 e 3, sempre com `aria-hidden="true"`.
- A marca é um alvo (três círculos) no mesmo quadrado laranja dos outros apps.
- No JS, use o objeto `ICONE` e o helper `svg()`. Sem biblioteca de ícones nem emoji como ícone.

## Acessibilidade e texto

- Foco visível em laranja; não remova outlines. Ao redesenhar, o foco volta pelo atributo `data-foco`.
- Cor nunca é o único sinal: marcado tem o check, atraso tem o texto "atrasada".
- `prefers-reduced-motion` desliga as transições.
- Português do Brasil, tom direto. Botões começam com verbo. Só a primeira letra maiúscula.
- Avisos de sucesso são curtos ("Meta criada!"). Erros começam com "Não foi possível …".
