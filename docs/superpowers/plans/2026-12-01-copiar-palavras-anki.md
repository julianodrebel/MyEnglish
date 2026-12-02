# Copiar palavras de hoje para o Anki — plano de implementação

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Na aba Hoje, um ícone em "Palavras de hoje" copia um prompt pronto (Sobre mim + 12 palavras) para o Claude Code gerar um `.txt` importável no Anki. O texto "Sobre mim" fica em `english.user_state.about_me` e é editado num diálogo aberto pelo menu da conta.

**Architecture:** Tudo continua em `index.html`, sem build e sem dependências. O estado novo, `sobreMim`, entra no bloco "onde parei (banco)", que já lê e grava `user_state`. Também entram um `<dialog>` nativo para editar o texto e uma função pura `promptAnki(semana, dia)` no bloco "hoje", chamada por delegação em `#hoje-corpo`.

**Tech Stack:** HTML/CSS/JS (ES module) em um arquivo, `supabase-js` v2 (schema `english`) e a Clipboard API (`navigator.clipboard.writeText`).

**Spec:** `docs/superpowers/specs/2026-12-01-copiar-palavras-anki-design.md`

## Global Constraints

- Nenhuma dependência, build ou arquivo JS/CSS novo. Tudo vai em `index.html`, nos blocos `// ---------- nome ----------` correspondentes.
- Nomes em português; 2 espaços, aspas simples, ponto e vírgula, `const`, arrow functions.
- Todo texto em `innerHTML` passa por `esc()`. O texto do Sobre mim entra no `textarea` via `.value`, nunca via `innerHTML`.
- Sem hex novo no CSS: cor nova vira token em `:root`. Alvos de toque ≥ 44px e inputs/textarea com 16px.
- Feedback: só `aviso(msg)` / `aviso(msg, true)`, sem `alert()`. Erros começam com "Não foi possível …".
- Nenhum dado pessoal no código. O Sobre mim só existe no banco.
- Coluna: `about_me text check (char_length(about_me) <= 2000)`. Textarea com `maxlength="2000"`.
- Não há testes automatizados no projeto e não se adiciona framework. A verificação é manual com `npx serve .`, em ~375px e ≥ 960px, com o console sem erros, como manda o `CLAUDE.md`.
- Git:
  - a base é a branch `delevop` (é esse o nome no repositório);
  - o trabalho fica em `feature/copiar-palavras-anki`;
  - mensagens de commit em inglês, no formato Conventional Commits;
  - **commit só se o usuário autorizou e push nunca sem pedido explícito**, porque push é deploy.
- O SQL da migração precisa ser rodado no Supabase pelo usuário **antes** de qualquer push.

## Review Focus

1. **Um salvamento apagar o outro:** navegar com as setas (o upsert de `salvarEstado` com `last_week/last_day`) e salvar o Sobre mim, em qualquer ordem e também com a linha de `user_state` ainda inexistente, não pode apagar nenhum dos dois campos. Coberto no Task 2, Step 4.
2. **Texto com caracteres especiais:** quebras de linha, aspas, `<script>`, `&` e emoji no Sobre mim precisam aparecer iguais no diálogo ao reabrir e no texto copiado. O texto copiado é texto puro, sem `esc()`. Coberto no Task 2, Step 4, e no Task 3, Step 3.
3. **Clipboard indisponível:** num contexto não seguro (ex.: celular abrindo `http://192.168.x.x:3000`), `navigator.clipboard` é `undefined`. O app precisa mostrar o aviso de erro, sem exceção no console. Coberto no Task 3, Step 3.
4. **Erro ao salvar com o diálogo aberto:** o `<dialog>` modal fica na *top layer*, por cima do `#aviso`. Por isso o erro de salvar é mostrado dentro do diálogo, e o diálogo continua aberto. Coberto no Task 2, Step 4.
5. **Troca de usuário:** depois de sair e entrar com outra conta, o Sobre mim do usuário anterior não pode aparecer no diálogo nem no texto copiado. Coberto no Task 2, Step 4.

---

### Task 1: Migração `about_me` e documentação do schema

**Files:**
- Modify: `README.md`:
  - `create table english.user_state` (~linhas 65–72): adicionar a coluna;
  - o comentário do topo do script (~linha 42);
  - a seção *Upgrading an existing database* (~linha 158, que hoje diz "No migrations yet").
- Modify: `CLAUDE.md`: na tabela "Banco de dados", a linha de `user_state` passa a citar `about_me`.

**Interfaces:**
- Produces: a coluna `english.user_state.about_me text null` (≤ 2000 caracteres), legível e gravável pelo dono, com os grants e policies que já existem.

- [ ] **Step 1: Criar a branch**

Run: `git switch delevop && git pull && git switch -c feature/copiar-palavras-anki`
Expected: `Switched to a new branch 'feature/copiar-palavras-anki'`. Os arquivos não rastreados (`docs/`, `.assetsignore`) vêm junto. Se o git falhar com "Operation not permitted" ou deixar arquivos `.lock`, peça permissão de exclusão para a pasta MyEnglish e repita.

- [ ] **Step 2: Atualizar o script e a migração no README**

- No `create table`: `about_me text check (char_length(about_me) <= 2000), -- texto "Sobre mim" do prompt de flashcards`.
- Depois do `create table`: `comment on column english.user_state.about_me is 'Texto "Sobre mim" usado no prompt de flashcards (Anki).';`.
- Em *Upgrading…*: um subtítulo `### 2026-12 — "About me" for the Anki prompt`, com o bloco exato do spec (`begin; alter table … add column if not exists about_me …; comment …; commit;`) e uma linha em inglês: "Run this in the Supabase SQL editor before deploying the new `index.html`."

- [ ] **Step 3: Pedir ao usuário que rode a migração e conferir**

Peça ao usuário para rodar o bloco de migração no SQL Editor do Supabase. Depois ele confere com:
`select column_name, data_type from information_schema.columns where table_schema = 'english' and table_name = 'user_state' and column_name = 'about_me';`
Expected: 1 linha, `about_me | text`.

- [ ] **Step 4: Commit (se autorizado)**

```bash
git add README.md CLAUDE.md docs/superpowers
git commit -m "docs: add about_me column to user_state schema"
```

---

### Task 2: Estado `sobreMim` e diálogo "Sobre mim"

**Files:**
- Modify: `index.html`:
  - `:root` (~linha 13): token novo `--veu: rgba(0, 0, 0, .6);` para o backdrop;
  - `<style>`, depois do bloco de `.menu-conta` (~linha 127): CSS do diálogo;
  - markup `#menu-conta` (~linha 302): botão `#abrir-sobre-mim` acima de `#sair`;
  - fim de `#tela-app`: `<dialog id="dialogo-sobre-mim">`;
  - `mostrarTela` (~linha 778): resetar `sobreMim`;
  - bloco "onde parei (banco)" (~linhas 860–880): `sobreMim`, `carregarEstado`, `salvarSobreMim`;
  - bloco "autenticação" (perto dos handlers do menu da conta, ~linha 745): handlers do diálogo.
- Modify: `DESIGN.md`:
  - tabela de componentes: `.dialogo` (`<dialog>` + `::backdrop` com `--veu`) e o item "Sobre mim" em `.menu-conta`;
  - nos tokens: `--veu`.

**Interfaces:**
- Consumes: a coluna `about_me` (Task 1).
- Produces:
  - `let sobreMim = ''` (string, nunca `null`) no escopo do módulo;
  - `async function salvarSobreMim(texto: string): Promise<boolean>`: `true` se gravou, `false` se deu erro.

- [ ] **Step 1: Carregar e resetar `sobreMim`**

- `carregarEstado()` seleciona `'last_week, last_day, about_me'` e faz `sobreMim = data?.about_me ?? ''`.
- `mostrarTela` faz `sobreMim = '';` junto com `diaVisto = { semana: 1, dia: 0 };`.
- `salvarEstado()` **não muda**.

- [ ] **Step 2: Implementar `salvarSobreMim(texto)`**

```js
const valor = texto.trim();
const { error } = await supabase.from('user_state')
  .upsert({ about_me: valor || null }, { onConflict: 'user_id' });
if (error) return false;
sobreMim = valor;
return true;
```

O aviso de sucesso e a mensagem de erro ficam por conta de quem chama, porque o erro precisa aparecer dentro do diálogo (Review Focus 4).

- [ ] **Step 3: Markup, CSS e handlers do diálogo**

Markup:
- `<dialog id="dialogo-sobre-mim" class="cartao dialogo" aria-labelledby="titulo-sobre-mim">` contendo:
  - um `<form method="dialog">` com `<h2 id="titulo-sobre-mim">Sobre mim</h2>`;
  - `<p class="dica">Vai no prompt dos flashcards, para as frases serem do seu cotidiano.</p>`;
  - `<textarea id="texto-sobre-mim" maxlength="2000" rows="8" aria-label="Sobre mim"></textarea>`;
  - `<p id="erro-sobre-mim" class="erro-dialogo" role="alert" hidden></p>`;
  - os botões `Cancelar` (`.botao`, `value="cancelar"`) e `Salvar` (`.botao.primario`, `id="salvar-sobre-mim"`, `type="button"`).
- No menu: `<button id="abrir-sobre-mim" class="botao" type="button">Sobre mim</button>`.

CSS:
- `.dialogo`: `width: min(560px, calc(100% - 32px))`, padding 20px, cor `var(--texto)`, `::backdrop { background: var(--veu); }`.
- Textarea: `padding: 12px 14px; min-height: 180px; resize: vertical; line-height: 1.45`.
- `.erro-dialogo`: `color: var(--erro)`, 14px.
- Botões numa linha, alinhados à direita, com `gap: 10px`.

Handlers:
- `#abrir-sobre-mim`:
  - `fecharMenuConta()`;
  - preencher `#texto-sobre-mim.value = sobreMim`;
  - esconder o erro;
  - `showModal()`;
  - focar o textarea.
- `#salvar-sobre-mim`:
  - desabilitar o botão;
  - `await salvarSobreMim(...)`;
  - se der `true`: `close()` + `aviso('Sobre mim salvo!')`;
  - se der `false`: mostrar `Não foi possível salvar o Sobre mim. Tente de novo.` em `#erro-sobre-mim`, sem fechar;
  - reabilitar o botão em qualquer caso.
- Esc e Cancelar fecham pelo comportamento nativo de `<dialog>` / `method="dialog"`. Ao fechar, o foco volta ao `#avatar`.

- [ ] **Step 4: Verificar no navegador**

Run: `npx serve .`, entrar com e-mail e senha e conferir em 375px e em 1280px:
- Avatar → "Sobre mim" abre o diálogo centralizado, com o fundo escurecido. O menu fecha.
- Salvar `Linha 1\n"aspas" <script>x</script> & 🎾`, reabrir: o texto aparece idêntico. Recarregar a página e reabrir: continua idêntico.
- Navegar com ‹ › e recarregar: o Sobre mim continua lá. Salvar o Sobre mim e recarregar: a aba Hoje abre no mesmo dia de antes.
- Com um usuário sem linha em `user_state` (ou depois de `delete from english.user_state where user_id = …` feito pelo usuário), salvar o Sobre mim e recarregar: o texto está salvo e a aba Hoje abre no primeiro dia pendente.
- Em DevTools → Network → Offline, clicar em Salvar: a mensagem de erro aparece dentro do diálogo, o diálogo continua aberto e o botão volta a ficar habilitado.
- Esc e Cancelar fecham sem salvar.
- Sair e entrar com outra conta (ou conferir que `sobreMim` volta a `''` em `mostrarTela`): o diálogo abre vazio.
- O console fica sem erros.

- [ ] **Step 5: Commit (se autorizado)**

```bash
git add index.html DESIGN.md
git commit -m "feat: add about me dialog stored in user_state"
```

---

### Task 3: Botão de copiar e `promptAnki`

**Files:**
- Modify: `index.html`:
  - utilidades (~linha 386): `slug()`;
  - `ICONE` (~linha 391): `copiar`;
  - CSS `.grupo-titulo` (~linha 65);
  - `desenharHoje()` (~linha 948): o botão no título;
  - bloco "hoje": `promptAnki()`;
  - listener de `#hoje-corpo` (~linha 967): o clique.
- Modify: `README.md`: a lista *Features* ganha um item em inglês (copy today's words as a ready Anki prompt; "About me" kept in the database).
- Modify: `DESIGN.md`: em `.grupo-titulo`, registrar "pode ter um `.icone` à direita (ex.: copiar palavras)".

**Interfaces:**
- Consumes: `sobreMim` (Task 2), `SEMANAS`, `palavrasDoGrupo(grupo)`, `normalizar(s)`, `aviso()`.
- Produces:
  - `const slug = (s) => string`: `normalizar(s)`, depois troca cada sequência de caracteres fora de `[a-z0-9]` por `-` e tira `-` das pontas. Ex.: `'Rotina diária'` → `'rotina-diaria'`, `'Frequência e tempo'` → `'frequencia-e-tempo'`.
  - `function promptAnki(semana: number, dia: number): string`, com `dia` de 0 a 5.

- [ ] **Step 1: Implementar `slug`, `ICONE.copiar` e `promptAnki`**

- `ICONE.copiar = svg('<rect x="9" y="9" width="11" height="11" rx="2"/><path d="M5 15V5a1 1 0 0 1 1-1h10"/>')`.
- `promptAnki` monta exatamente o texto da seção "Texto copiado" do spec:
  - linhas unidas com `\n`;
  - `{slug}` = `slug(s.v[dia][0])`;
  - lista = `palavrasDoGrupo(s.v[dia]).map((p) => \`${p.termo} — ${p.traducao}\`)`.
- Com `sobreMim` vazio:
  - o bloco `Sobre mim:` + texto + linha em branco sai;
  - a regra "Use o que está em "Sobre mim". Se precisar…" é trocada por `- Me pergunte o que precisar saber sobre mim antes de criar as frases.`.
- O texto não passa por `esc()`: é texto puro para a área de transferência.

- [ ] **Step 2: Ligar o botão e o CSS**

- No título de `desenharHoje()`: `<button class="icone" type="button" data-copiar-palavras aria-label="Copiar palavras de hoje para o Anki">${ICONE.copiar}</button>`, depois do `<span>`.
- `.grupo-titulo` passa a usar `align-items: center`. O `.icone` ali dentro ganha `margin: -10px -10px -10px 0`, para o alvo de 44px não aumentar a altura da linha. O `span` continua empurrando para a direita.
- No listener de `#hoje-corpo`, antes do `data-ir-pendente`:

```js
if (e.target.closest('[data-copiar-palavras]')) {
  try {
    await navigator.clipboard.writeText(promptAnki(diaVisto.semana, diaVisto.dia));
    aviso('Palavras copiadas!');
  } catch {
    aviso('Não foi possível copiar as palavras.', true);
  }
  return;
}
```

O acesso `navigator.clipboard.writeText` com `clipboard` sendo `undefined` lança `TypeError` dentro do `try`, então o `catch` cobre também o Review Focus 3.

- [ ] **Step 3: Verificar no navegador**

Run: `npx serve .` em 375px e em 1280px.

- **Semana 1, segunda, com o Sobre mim preenchido:** tocar no ícone mostra "Palavras copiadas!". Colando num editor, o texto copiado:
  - começa com `Construa frases do meu cotidiano em inglês`;
  - contém `anki-semana-1-apresentacao.txt`, `#separator:tab`, `#html:false` e `#tags:english semana-1 apresentacao`;
  - contém o Sobre mim com as quebras de linha e os caracteres especiais (`<script>`, `&`, emoji) iguais aos salvos;
  - contém `Tema da semana: Quem sou eu: apresentação e rotina`;
  - contém `Grupo: Apresentação`;
  - termina com exatamente 12 linhas `termo — tradução`, a primeira sendo `introduce myself — me apresentar`.
- **Semana 1, terça:** o arquivo e as tags usam `rotina-diaria`.
- **Sobre mim vazio** (salvar o campo em branco): o texto não tem `Sobre mim:` e tem `Me pergunte o que precisar saber sobre mim antes de criar as frases.`.
- **Domingo:** o título "Teste da semana" aparece sem ícone. Com o roteiro concluído, a tela de conclusão aparece sem erro.
- **Clipboard indisponível:** abrir pelo IP da rede (`http://<ip>:3000`) no celular, ou rodar `delete navigator.clipboard` no console. Tocar no ícone mostra "Não foi possível copiar as palavras." e o console fica sem erro não tratado.
- **Layout:** o ícone fica alinhado à direita do título, a seção não ganha espaço extra e o foco por teclado mostra o contorno laranja.

- [ ] **Step 4: Commit (se autorizado)**

```bash
git add index.html README.md DESIGN.md
git commit -m "feat: copy today's words as an Anki prompt"
```

---

### Task 4: Registrar as decisões e revisar o conjunto

**Files:**
- Modify: `CLAUDE.md`: em "Decisões", acrescentar estas duas entradas:
  - **Sobre mim no banco:** o texto fica em `user_state.about_me`, nunca no código, porque o `index.html` é público. É editado no menu da conta.
  - **Prompt do Anki:** é Natural Method (frente = palavra, verso = frase do cotidiano, sem tradução); a tradução vai só como contexto; o resultado é um `.txt` com cabeçalhos `#separator:tab`, `#html:false` e `#tags`.

- [ ] **Step 1: Escrever as decisões no `CLAUDE.md`**

- [ ] **Step 2: Passada final**

Run: `git diff delevop --stat`
Expected: só `index.html`, `README.md`, `DESIGN.md`, `CLAUDE.md` e `docs/superpowers/…` alterados.

Repetir em 375px e em 1280px um ciclo completo (editar o Sobre mim → copiar → colar), com o console limpo. Conferir no diff que nenhum trecho do texto "Sobre mim" do usuário aparece em `index.html` ou em qualquer arquivo versionado, porque não pode haver dado pessoal no código.

- [ ] **Step 3: Commit (se autorizado)**

```bash
git add CLAUDE.md
git commit -m "docs: record about me and Anki prompt decisions"
```

Push e pull request para `delevop` só com pedido do usuário, e depois de confirmado que a migração do Task 1 foi aplicada.
