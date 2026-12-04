# 5 skills para ter uma empresa com IA

Uma skill é um conjunto de instruções que ensina o Claude a fazer uma tarefa específica do jeito certo, sempre igual. Você instala uma vez e passa a pedir em português, sem programar.

Existem muitas skills públicas. Estas cinco são as que mais fazem diferença para quem quer tocar uma empresa com IA: achar o que falta, lembrar do que já foi feito, apresentar, gravar e editar.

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

## 2. Claude-Mem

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

## 3. Frontend Slides

**O que faz pela sua empresa:** cria apresentações bonitas em página web (um único arquivo HTML) a partir de uma conversa, ou converte um PowerPoint. Serve para proposta, pitch e treinamento, sem depender de designer.

**Link oficial:** https://github.com/zarazhangrui/frontend-slides

**Como instalar:** no Claude Code, um comando por vez:

```
/plugin marketplace add https://github.com/zarazhangrui/frontend-slides
/plugin install frontend-slides@frontend-slides
```

Depois use `/frontend-slides:frontend-slides`.

**Custo e ressalvas:** gratuita, licença MIT. Exportar para PDF usa Node.js e instala uma ferramenta de captura de tela automaticamente. Animações não vão para o PDF.

---

## 4. HyperFrames

**O que faz pela sua empresa:** o Claude monta vídeos a partir de uma descrição: vídeo de lançamento, explicativo, legendas, gráficos, formato vertical. Você ajusta pedindo em português ("título maior", "corte mais rápido").

**Link oficial:** https://github.com/heygen-com/hyperframes (feito pela HeyGen)

**Como instalar:** num terminal, rode:

```
npx skills add heygen-com/hyperframes
```

Ou cole no Claude Code: "Instale as skills do repositório https://github.com/heygen-com/hyperframes". Também existe um aplicativo gratuito para Mac, Windows e Linux, com link no repositório.

**Custo e ressalvas:** o framework é gratuito, licença Apache 2.0. O aplicativo Studio tem plano gratuito e um plano Pro pago, que inclui modelos de vídeo, imagem, voz e música. Exige Node.js 22.19 ou superior.

---

## 5. Video Use

**O que faz pela sua empresa:** edita o vídeo bruto por conversa. Corta pausas e vícios de fala, ajusta cor, coloca legenda e devolve o arquivo final. Bom para quem grava conteúdo e não tem editor.

**Link oficial:** https://github.com/browser-use/video-use

**Como instalar:** cole no Claude Code: "Configure para mim https://github.com/browser-use/video-use. Leia o install.md primeiro." O próprio Claude faz a instalação e pede a chave quando precisar.

**Custo e ressalvas:** gratuita, licença MIT. Precisa do programa ffmpeg e de uma chave de API da ElevenLabs para transcrever o áudio. A ElevenLabs cobra pelo uso conforme o plano da conta, então confira os preços dela antes. Guarde a chave só no seu computador e nunca a publique.

---

## Créditos

Cada skill pertence aos seus autores e mantenedores. Este repositório não contém código deles, só links e instruções de instalação. Vá aos originais para documentação completa, atualizações e para apoiar os projetos:

- Find Skills: https://github.com/vercel-labs/skills
- Claude-Mem: https://github.com/thedotmack/claude-mem
- Frontend Slides: https://github.com/zarazhangrui/frontend-slides
- HyperFrames: https://github.com/heygen-com/hyperframes
- Video Use: https://github.com/browser-use/video-use

Preços, comandos e requisitos mudam. Se algo não funcionar como descrito, vale a documentação do projeto original.

---

## Uma empresa inteira no seu Claude

Skills avulsas resolvem tarefas. Uma empresa rodando em cima do Claude precisa de método para ligar tudo. Mostro como montar isso na aula:

https://analise.senseidevendas.com.br/aulasecreta?utm_source=github&utm_medium=readme&utm_campaign=reels-sk7vm
