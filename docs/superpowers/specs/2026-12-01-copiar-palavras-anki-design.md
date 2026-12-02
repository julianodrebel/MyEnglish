# Copiar as palavras de hoje para o Anki — design

Data: 2026-12-01 · Tamanho: mudança pequena (só `index.html`, uma coluna no banco e a documentação)

## Intenção

Na aba **Hoje**, a seção **Palavras de hoje** ganha um botão que copia para a área de transferência um prompt pronto com as 12 palavras do dia. O usuário cola esse prompt no Claude Code, que monta frases do cotidiano dele e devolve um arquivo para importar no Anki.

Os cards seguem o **Natural Method**, sem tradução: na **frente** fica só a palavra em inglês e no **verso** uma frase completa em inglês que usa a palavra numa situação real da vida do usuário.

Para as frases fazerem sentido, o prompt leva um parágrafo **"Sobre mim"**. Ele fica guardado no banco, e não no código, porque o `index.html` é público.

## Objetivos

- Copiar com um toque o prompt com as palavras do dia (segunda a sábado).
- O prompt faz o Claude Code:
  - criar frases do cotidiano do usuário, sem lacunas e sem tradução no card;
  - perguntar antes de criar quando faltar informação sobre o usuário;
  - salvar um `.txt` pronto para importar no Anki.
- O usuário consegue escrever e editar o texto "Sobre mim" dentro do app, e o texto fica sincronizado entre aparelhos.

## Fora do escopo

- Escolher quais palavras copiar: são sempre as 12.
- Ter botão no domingo, que não tem "Palavras de hoje" e continua como está.
- Gerar frases dentro do app, chamar uma API de IA ou integrar direto com o Anki (AnkiConnect).
- Ter o botão em outras abas (Roteiro, Vocabulário).

## O que não pode acontecer

- Dado pessoal no `index.html` ou em qualquer arquivo servido pelo site.
- Tradução indo para o card. A tradução só entra no prompt como contexto para desambiguar o sentido da palavra.
- O salvamento do "onde parei" apagar o "Sobre mim", ou o contrário.

## Abordagens consideradas

| | Abordagem | Trade-off |
| --- | --- | --- |
| **A (escolhida)** | Coluna `about_me` em `english.user_state` + item "Sobre mim" no menu da conta para editar | Um `alter table`; grants e policies já cobrem; edição no app |
| B | A mesma coluna, editada só pelo Table Editor do Supabase | Menos código, mas editar texto longo no painel é ruim |
| C | Tabela nova `english.profile` | Repete grant/RLS por causa de um campo; `user_state` já é 1 linha por usuário |
| Descartada | `user_metadata` do Supabase Auth | Usuário compartilhado com gym e account; o dado viaja no JWT |

O usuário escolheu a **A**.

## Decisões do usuário

- **Conteúdo copiado:** um prompt pronto, seguido da lista `termo — tradução`, com o contexto da semana (tema e grupo).
- **Formato do card:** frente = palavra; verso = frase do cotidiano, sem lacuna e sem tradução.
- **Comportamento do Claude Code:** se precisar de informação para a frase, pergunta antes de criar.
- **Resultado:** precisa ser importável no Anki.
- **Parágrafo "Sobre mim":** vai no prompt e é guardado no banco.
- **Botão:** ícone redondo no título "Palavras de hoje · {grupo}".
- **Domingo:** sem botão.
- **Palavras:** sempre as 12.

## Design

### Banco

```sql
begin;
alter table english.user_state
  add column if not exists about_me text check (char_length(about_me) <= 2000);
comment on column english.user_state.about_me is 'Texto "Sobre mim" usado no prompt de flashcards (Anki).';
commit;
```

- `grant select, insert, update, delete on english.user_state to authenticated` e as policies `state_*_own` já cobrem a coluna nova.
- Quando ainda não existe linha, o upsert só com `about_me` insere com `last_week = 1` (default) e `last_day = null`. `carregarEstado()` já trata esse caso como "sem dia salvo".
- **README:** acrescentar a coluna no `create table` da seção 2 e colocar este SQL em *Upgrading an existing database*, que hoje diz "No migrations yet".
- **Ordem de publicação:** rodar o SQL no Supabase **antes** do push.

### Estado e carregamento (bloco "onde parei (banco)")

- Nova variável de módulo `let sobreMim = '';`.
- `carregarEstado()` passa a selecionar `last_week, last_day, about_me` e preenche `sobreMim`.
- `salvarEstado()` não muda: o upsert só envia `last_week` e `last_day`, então `about_me` fica preservado.
- Nova função `salvarSobreMim(texto)`:
  - faz `upsert({ about_me: texto.trim() || null }, { onConflict: 'user_id' })`;
  - no sucesso, atualiza `sobreMim` e mostra `aviso('Sobre mim salvo!')`;
  - no erro, mostra `aviso('Não foi possível salvar o Sobre mim: …', true)`.

### "Sobre mim" (menu da conta)

O menu da conta (`#menu-conta`) ganha o botão **"Sobre mim"**, acima de "Sair". Ele abre um `<dialog>` nativo, com `showModal()`:

```
┌─────────────────────────────────────┐
│ Sobre mim                           │
│ Vai no prompt dos flashcards, para  │
│ as frases serem do seu cotidiano.   │
│ ┌─────────────────────────────────┐ │
│ │ Escreva aqui sobre você: rotina,│ │
│ │ trabalho, hobbies...            │ │
│ └─────────────────────────────────┘ │
│                     0/2000          │
│ [ Cancelar ]   [ Salvar ]           │
└─────────────────────────────────────┘
```

- Visual: superfície `.cartao`; `textarea` com fonte de 16px, altura mínima de ~8 linhas e `maxlength="2000"`. "Salvar" é `.botao.primario`, a única ação principal do diálogo; "Cancelar" é `.botao`.
- O fundo usa `::backdrop` com um token novo em `:root`.
- Comportamento:
  - Esc ou "Cancelar" fecham sem salvar.
  - Ao abrir, o diálogo preenche o campo com `sobreMim` e fecha o menu da conta.
  - O botão "Salvar" fica desabilitado enquanto grava.
- No celular, o diálogo ocupa a largura menos 16px de cada lado. No desktop, tem largura máxima de ~560px e fica centralizado.

### Botão de copiar (bloco "hoje")

- `ICONE.copiar`: dois retângulos sobrepostos, no padrão de `svg()`.
- No título da seção, de segunda a sábado:
  `<h2 class="sobretitulo grupo-titulo">Palavras de hoje <span>{grupo}</span> <button class="icone" data-copiar-palavras aria-label="Copiar palavras de hoje para o Anki">…</button></h2>`
- O `.grupo-titulo` precisa alinhar o ícone de 44px sem aumentar o espaçamento da seção. O ajuste fino de CSS fica com quem implementar.
- O clique é tratado no listener delegado que já existe em `#hoje-corpo`. Ele chama `navigator.clipboard.writeText(promptAnki(diaVisto.semana, diaVisto.dia))`.
  - No sucesso: `aviso('Palavras copiadas!')`.
  - Se falhar, ou se `navigator.clipboard` não existir: `aviso('Não foi possível copiar as palavras.', true)`.

### Texto copiado — `promptAnki(semana, dia)`

O nome do arquivo e as tags usam um slug do tema do grupo. Ele é feito com `normalizar()`, trocando o que não for letra ou número por `-` (ex.: "Rotina diária" → `rotina-diaria`).

```
Construa frases do meu cotidiano em inglês para as palavras abaixo, para flashcards do Anki no Natural Method (sem tradução).

Regras:
- Frente do card: só a palavra ou expressão em inglês, exatamente como está na lista.
- Verso do card: uma frase completa e natural em inglês usando a palavra, numa situação real da minha vida.
- Use o que está em "Sobre mim". Se precisar de mais informação minha para alguma frase, me pergunte antes de criar.
- Não deixe lacunas nas frases.
- As traduções da lista servem só para você entender o sentido. Não coloque tradução nos cards.

Resultado: salve um arquivo anki-semana-{semana}-{slug}.txt para importar no Anki, com estas linhas de cabeçalho e depois uma linha por palavra, com a palavra e a frase separadas por um tab:
#separator:tab
#html:false
#tags:english semana-{semana} {slug}

Sobre mim:
{sobreMim}

Tema da semana: {s.t}
Grupo: {grupo[0]}

Palavras:
{termo} — {traducao}
… (12 linhas)
```

Quando `sobreMim` está vazio, o bloco "Sobre mim" sai inteiro, e a regra passa a ser: "Me pergunte o que precisar saber sobre mim antes de criar as frases."

## Documentação

- `README.md` (em inglês): incluir o item em *Features* (copiar o prompt do Anki e o "Sobre mim"), a coluna no script do schema e a migração.
- `DESIGN.md`: registrar o ícone dentro de `.grupo-titulo`, o diálogo (`<dialog>` + backdrop, componente novo) e o item "Sobre mim" no menu da conta.
- `CLAUDE.md`: registrar em *Decisões* que o "Sobre mim" fica em `user_state.about_me` e nunca no código, por ser dado pessoal num site público; atualizar a tabela de `user_state`.

## Validação

- Servir localmente (`npx serve .`) e testar em ~375px e em ≥960px, com o console sem erros. `localhost` conta como contexto seguro para a clipboard.
- Copiar com e sem "Sobre mim" preenchido e colar num editor para conferir o texto.
- Conferir que navegar com as setas (o que dispara `salvarEstado`) não apaga o "Sobre mim".
- Conferir que no domingo não aparece botão e que, com o roteiro concluído, nada quebra.

## Fica com quem implementar

- CSS fino do alinhamento do ícone no título e do diálogo, dentro dos tokens do `DESIGN.md`.
- Desenho exato do ícone de copiar.
- Contador `0/2000` no diálogo: opcional.

## Git

- A base informada no `CLAUDE.md` é `develop`, mas no repositório a branch se chama `delevop`. O trabalho sai dela numa branch de feature (ex.: `feature/copiar-palavras-anki`).
- Commit, push e merge só com pedido do usuário. Push é deploy, então a migração precisa ser aplicada antes.
