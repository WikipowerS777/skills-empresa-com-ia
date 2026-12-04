# 5 skills para ter uma empresa com IA

Uma skill é um conjunto de instruções que ensina o Claude a fazer uma tarefa específica do jeito certo, sempre igual. Você instala uma vez e passa a pedir em português, sem programar.

Existem muitas skills públicas. Estas cinco são as que mais fazem diferença para quem quer tocar uma empresa com IA: achar a skill certa, fazer o Claude planejar antes de agir, lembrar do que já foi feito, cuidar do visual das suas páginas e melhorar as próprias skills com o uso.

Todas são gratuitas para instalar. Onde há custo ou ressalva, está dito abaixo.

---

## 1. Find Skills

**O que faz pela sua empresa:** quando você precisa de algo novo, o Claude procura sozinho uma skill pronta para aquilo e instala. Você descreve a tarefa e ele busca no catálogo público, em vez de você caçar na internet.

**Link oficial:** https://github.com/vercel-labs/skills (a skill fica na pasta `skills/find-skills`)

**Como instalar:** num terminal com Node.js instalado, rode:

```
npx skills add vercel-labs/skills --skill find-skills
```

Ou cole no Claude Code: "Instale a skill find-skills do repositório https://github.com/vercel-labs/skills".

**Custo e ressalvas:** gratuita, licença MIT. Skills de terceiros que ela encontrar podem executar instruções no seu computador. Leia o que o Claude for instalar antes de aceitar.

---

## 2. Superpowers

**O que faz pela sua empresa:** muda o jeito do Claude trabalhar. Em vez de sair fazendo, ele primeiro pergunta o que você quer de verdade, mostra o plano em pedaços curtos para você aprovar e só então executa, revisando o próprio trabalho no caminho. É um método de desenvolvimento de software, feito para quem constrói sites, sistemas e automações com o Claude Code.

**Link oficial:** https://github.com/obra/superpowers

**Como instalar:** dentro do Claude Code, rode:

```
/plugin install superpowers@claude-plugins-official
```

As skills ativam sozinhas quando você começa a construir algo. Reinicie o Claude Code depois.

**Custo e ressalvas:** gratuita, licença MIT. Ela deixa o Claude mais lento e mais cuidadoso de propósito: faz perguntas e pede aprovação antes de executar. O projeto tem uma coleta anônima mínima, que só envia a versão instalada e aparece numa tela opcional do recurso de brainstorming; desliga com a variável de ambiente `SUPERPOWERS_DISABLE_TELEMETRY`. Os autores também oferecem suporte comercial para empresas, opcional.

---

## 3. Claude-Mem

**O que faz pela sua empresa:** dá memória ao Claude entre conversas. Ele registra o que foi feito em cada sessão e traz o contexto relevante de volta na próxima, então você para de repetir quem é sua empresa e o que já decidiu.

**Link oficial:** https://github.com/thedotmack/claude-mem

**Como instalar:** num terminal, rode:

```
npx claude-mem install
```

Ou, dentro do Claude Code, um comando por vez:

```
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
```

Reinicie o Claude Code depois.

**Custo e ressalvas:** o projeto é gratuito, licença Apache 2.0, e a memória fica no seu computador. O instalador oferece um serviço opcional pago (período de teste de 30 dias que pede cartão); dá para usar sem ele, com o seu próprio plano da Anthropic. Há coleta anônima de uso ligada por padrão; o comando `npx claude-mem telemetry disable` desliga.

---

## 4. Impeccable

**O que faz pela sua empresa:** dá ao Claude vocabulário e critério de design. Você pede "mais ousado", "mais limpo" ou "revise o design", e ele aplica um roteiro pronto para aquele ajuste. Também tem um revisor que avalia usabilidade e acessibilidade e um detector de 62 regras que aponta os vícios clássicos de página feita por IA (mesma fonte para tudo, degradê roxo, cartão dentro de cartão). Funciona melhor em páginas que já existem: você aponta o que quer melhorar e vai refinando.

**Link oficial:** https://github.com/pbakaus/impeccable

**Como instalar:** num terminal com Node.js, na pasta do seu projeto, rode:

```
npx impeccable install
```

Reinicie o Claude Code e rode `/impeccable init` uma vez por projeto. O instalador também oferece uma verificação automática de design; vale aceitar. Pelo Claude Code dá para instalar assim: `/plugin marketplace add pbakaus/impeccable`.

**Custo e ressalvas:** gratuita, licença Apache 2.0. O instalador pergunta se você aceita telemetria anônima (quais direções de design foram mostradas e escolhidas, sem seu código nem nome de projeto); dá para recusar ou desligar com `npx impeccable telemetry off`. Sem telemetria, ele não busca as direções de design do catálogo online. Ajuda a evitar o "jeito de IA", mas não substitui o olhar de um designer.

---

## 5. Task Observer

**O que faz pela sua empresa:** acompanha as suas sessões de trabalho com o Claude e percebe quando você corrige o resultado, repete uma tarefa ou falta uma skill. Com isso, sugere melhorias nas skills que você já tem e propõe skills novas, sempre com a evidência de cada sugestão. Nada muda sem a sua aprovação: ele não altera suas skills sozinho.

**Link oficial:** https://github.com/rebelytics/one-skill-to-rule-them-all (a skill fica na pasta `skills/task-observer`)

**Como instalar:** num terminal com Node.js instalado, rode:

```
npx skills@1.8.1 add rebelytics/one-skill-to-rule-them-all --skill task-observer
```

Ou, dentro do Claude Code, um comando por vez:

```
/plugin marketplace add rebelytics/one-skill-to-rule-them-all
/plugin install task-observer@one-skill-to-rule-them-all
```

Instalar não basta para ela funcionar: é preciso ativar, colando no seu `CLAUDE.md` o bloco de ativação descrito no repositório (arquivo `references/environments.md`) e, no Claude Code, ligando o gancho de início de sessão. Peça ao próprio Claude para ler o repositório e fazer isso com você.

**Custo e ressalvas:** gratuita, licença CC BY 4.0 (exige dar crédito ao autor). Usa cerca de 10 mil tokens do seu limite em toda sessão. O próprio autor avisa que ela rende mais quando você já tem várias skills; com poucas, a memória do próprio Claude pode bastar. Em uso normal, não acessa a internet.

---

## Créditos

Cada skill pertence aos seus autores e mantenedores. Este repositório não contém código deles, só links e instruções de instalação. Vá aos originais para documentação completa, atualizações e para apoiar os projetos:

- Find Skills: https://github.com/vercel-labs/skills
- Superpowers: https://github.com/obra/superpowers
- Claude-Mem: https://github.com/thedotmack/claude-mem
- Impeccable: https://github.com/pbakaus/impeccable
- Task Observer: https://github.com/rebelytics/one-skill-to-rule-them-all

Preços, comandos e requisitos mudam. Se algo não funcionar como descrito, vale a documentação do projeto original. Skills de terceiros executam instruções no seu computador: leia o que o Claude for instalar antes de aceitar.

---

## Uma empresa inteira no seu Claude

Skills avulsas resolvem tarefas. Uma empresa rodando em cima do Claude precisa de método para ligar tudo. Mostro como montar isso na aula:

https://analise.senseidevendas.com.br/aulasecreta?utm_source=github&utm_medium=readme&utm_campaign=reels-sk7vm
