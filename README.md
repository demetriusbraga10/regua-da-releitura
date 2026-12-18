# Régua da releitura

Avisos de custo para conversas longas no Claude Code.

**Página para escolher e instalar:** https://demetriusbraga10.github.io/regua-da-releitura/

## O problema

Antes de cada resposta, o Claude relê a conversa inteira: as instruções, os arquivos abertos, tudo o que já foi dito. Conversa longa custa mais por resposta, e a conta cresce sem dar sinal. Numa medição de 32.932 respostas reais, em 19 dias:

| Tamanho da conversa | Custo médio por resposta (valor de API) |
|---|---|
| até 250 mil tokens | US$ 0,12 |
| de 250 a 400 mil | US$ 0,15 |
| acima de 400 mil | US$ 0,33, quase 3 vezes mais |

Outros achados da mesma medição:
- **~70 mil tokens** já são relidos antes da sua primeira palavra (instruções, ferramentas, conectores, memória).
- **42% do valor** foi gravação de cache, mais que a releitura. O cache vence depois de 1 hora parada, e a conversa inteira é gravada de novo pelo dobro do preço de entrada.
- **1 em cada 6 leituras** de arquivo repetia um arquivo que já estava na conversa e não tinha mudado.

Na assinatura, esse peso aparece como limite de uso que acaba mais cedo.

## O que a régua instala

Você escolhe os itens na página. Os recomendados (Minha régua, Aviso por faixa, Continuação em sequência e Comando /regua) já vêm marcados.

| Item | O que faz |
|---|---|
| Minha régua | Mede os seus últimos 30 dias, só lendo: faixas, gravação de cache, retomadas depois de 1 hora, arquivos relidos. |
| Aviso por faixa | Avisa quando a conversa entra na faixa amarela (250 mil) e na vermelha (400 mil). Na vermelha, o Claude oferece um resumo de passagem para seguir numa conversa nova. |
| Continuação em sequência | O comando `/continuar` escreve o resumo de passagem e dá à conversa nova o título da anterior com o próximo número (Assunto 01, 02, 03). Se o app agrupa conversas, a nova fica no mesmo grupo. |
| Comando /regua | Mostra a sua régua quando você quiser, dentro de qualquer conversa. |
| Trava de retomada cara | Segura uma vez a mensagem que retoma uma conversa grande depois de 1 hora parada. Enviando de novo, passa. |
| Leitura sem repetição | Lembra o Claude de que um arquivo já está na conversa e não mudou. A segunda tentativa abre normalmente. |
| Raio-x da base | Lista o que entra em toda conversa nova, com o peso de cada parte, e propõe cortes. Não muda nada sem o seu ok. |
| Subagentes de leitura mais leves | Propõe passar para o Sonnet os subagentes que só leem e resumem. Aplica só com o seu ok. |

As faixas podem ser ajustadas na página. Em modelos com janela de 200 mil tokens, a instalação usa 60% e 80% da janela.

## Como instalar

A página monta um pedido em texto. Quem instala é o próprio Claude Code da sua máquina: ele escreve scripts pequenos e configura os hooks.

1. Abra a [página](https://demetriusbraga10.github.io/regua-da-releitura/) e marque os itens.
2. Cole o pedido onde você usa o Claude Code:
   - **Extensão do VS Code ou do Cursor:** "Copiar o pedido", numa conversa nova.
   - **App Claude desktop:** "Copiar o pedido", numa conversa nova da aba **Code**. No chat comum não instala.
   - **Terminal** (PowerShell, Terminal do Mac ou do Linux) com o comando `claude`: "Copiar a linha do terminal".
3. Leia o plano e dê ok. Antes de gravar, o Claude Code faz backup do `settings.json` e pede licença para cada arquivo.

Basta instalar uma vez por computador. O terminal, a extensão e a aba Code do desktop usam a mesma configuração (`~/.claude`). A régua não vale para sessões na nuvem nem para o claude.ai no navegador.

O texto completo do pedido está em [PEDIDO.md](PEDIDO.md), para você ler antes.

## Recomendações

1. Comece com os itens que já vêm marcados. Os outros, depois de uma semana olhando os números.
2. Leia o plano antes de dar ok.
3. Não precisa instalar nada antes: o Claude usa Python se tiver; se não, Node; se não, PowerShell no Windows.
4. Os avisos começam a valer na próxima conversa que você abrir.
5. Cada app mostra o aviso de um jeito. Se ele não aparecer quando a conversa crescer, peça ao Claude para trocar por uma notificação do sistema.
6. A instalação é uma conversa curta, feita uma vez. No teste, com Minha régua, Aviso por faixa e /regua, ela equivaleu a cerca de US$ 1,60 em valor de API. Na assinatura, isso sai do limite de uso.
7. **Um assunto, uma fila de conversas.** Quando a conversa ficar longa, continue numa nova com o mesmo título e o próximo número (Assunto 01, Assunto 02...), no mesmo grupo da anterior. O resumo de passagem leva o que importa, a conversa nova começa leve e o histórico do assunto fica em ordem. O `/continuar` faz isso por você.

## Ferramentas parentes

A régua não é a única forma de olhar o gasto do Claude Code. Se você só precisa de uma parte, estas ferramentas fazem bem o pedaço delas e convivem com a régua:

| Ferramenta | O que faz | Em relação à régua |
|---|---|---|
| [ccusage](https://www.npmjs.com/package/ccusage) | Relatórios de uso e custo por dia, mês e conversa, a partir dos mesmos registros locais. | Mais madura para medir. Não avisa durante a conversa. |
| [Claude Code Usage Monitor](https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor) | Acompanha o consumo ao vivo, no terminal. | Olha o total; a régua olha o tamanho de cada conversa. |
| [ccstatusline](https://github.com/sirmalloc/ccstatusline) | Mostra na barra de status quanto da janela de contexto já foi usado. | Mostra o número o tempo todo; a régua avisa só nas faixas e fala em custo. |
| [claude-session-budget](https://pypi.org/project/claude-session-budget/) | Pausa as ferramentas perto do limite de 5 horas da assinatura. | Controla o gasto total; a régua controla o peso de cada conversa. |
| [claude-handoff](https://github.com/392fyc/claude-handoff) | Comando `/handoff` para passar o trabalho a uma sessão nova. | Parente do `/continuar`, que soma o título em sequência e o mesmo grupo. |

O que não achamos nelas, num levantamento de dezembro de 2026: aviso por faixa pensado no custo da releitura, trava para retomada depois de 1 hora parada, leitura de arquivo sem repetição e instalação por um pedido em texto, sem baixar nada.

## Privacidade

Nada sai do seu computador. Os scripts ficam em `~/.claude/regua/` e só leem os registros de conversa que o próprio Claude Code já guarda na sua máquina (`~/.claude/projects`). A página não coleta nem envia nada: ela só monta o texto do pedido no seu navegador.

## Como desfazer

- Peça ao Claude Code: "desinstale a Régua da releitura". As instruções ficam em `~/.claude/regua/LEIA-ME.md`.
- Ou à mão: copie de volta o `settings.json` guardado em `~/.claude/backup-regua-<data>/` e apague a pasta `~/.claude/regua`.

## O que já foi testado

Em dezembro de 2026, no Windows, com o Claude Code 2.1.351 instalado do zero e os três itens padrão. O pedido montou o plano e esperou o ok. A instalação gravou os scripts, os hooks e o `/regua`. Numa sessão nova, os hooks dispararam sozinhos e o `/regua` mostrou a medição. Com conversas de exemplo, os avisos saíram uma vez por faixa.

Ainda não testados numa instalação do zero: continuação em sequência, trava de retomada, leitura sem repetição, raio-x da base e subagentes. A continuação em sequência (título com o próximo número pelo `/rename` e a conversa no mesmo grupo) já é usada no dia a dia do estúdio, na extensão do VS Code. A leitura sem repetição usa a mesma lógica que já roda em uso diário no estúdio.

Os preços de API usados na conta são os de novembro de 2026: Opus 5.5 US$ 4 / 20 e Fable 5.2 US$ 8 / 40 por milhão de tokens (entrada / saída); leitura do cache US$ 0,20.

## In English, briefly

A page that builds a plain-text request you paste into Claude Code (VS Code, the desktop app's Code tab, or a terminal). Claude Code then installs local hooks that warn you when a conversation gets expensive (250k / 400k tokens), a `/continuar` command that hands the topic over to a new conversation named in sequence (Topic 01, 02, 03) and kept in the same group, plus an optional usage report (`/regua`). Everything runs locally; nothing is sent anywhere. The page and the request are in Brazilian Portuguese.

## Licença

MIT. Feito pelo estúdio Demétrius Braga.
