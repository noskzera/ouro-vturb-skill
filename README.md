# Ouro VTurb — skill

O conteúdo do **Ouro VTurb** reorganizado como *skill* para agentes de código
(Claude Code, Codex, Kimi code, Open Code, GitHub Copilot CLI, Amp). Em vez de abrir o PDF e caçar a tabela, você
pergunta e o agente responde com o número e o nome de quem disse.

> **"1,4% de conversão em VSL é bom?"**
> Está entre otimizável e escala. A faixa que escala é 1,5–2% em frio. No info BR,
> 2% = "abriu muito bem" e 1,5% = promissora (Felipe Ferreira) — toda oferta de múltiplos
> 7 dígitos dele convertia acima de 2%. Abaixo de 1% só escala se o tráfego for muito barato:
> tem nutra gringa escalando a 0,4–0,5% porque os criativos traziam gente barata (Arthur PC).

O material original é a engenharia reversa de **185 entrevistas** do canal VTurb — 507,4 horas,
216 operadores e copywriters de 7 a 9 dígitos por mês. Nada foi arredondado, e onde os
operadores discordam a divergência está registrada como divergência.

---

## Por que não jogar o PDF no contexto

O documento tem 327 páginas — cerca de **247 mil tokens**. A skill quebra isso em camadas
e carrega só a que a pergunta exige:

| Cenário | Tokens na pergunta | |
|---|---:|---:|
| PDF inteiro no contexto | ~247.000 | — |
| Pergunta de número ou de régua | **~3.700** | **−98,5%** |
| Pergunta que abre um capítulo | ~10.300 | −95,8% |
| Pior caso (o capítulo mais denso) | ~17.100 | −93,1% |

E o custo não é o único ponto:

- **Cabe em qualquer janela.** 247k tokens não entra no contexto de vários modelos. A skill entra em todos.
- **Você paga a cada pergunta.** Contexto não é carregado uma vez — ele reentra a cada turno da conversa.
- **Atenção também é recurso.** Um PDF de 327 páginas no contexto dilui o foco do modelo. Entregar a tabela certa dá resposta melhor, não só mais barata.
- **Navegação por tópico.** Os 187 padrões são indexados pelo nome; achar "order bump" é uma linha de índice, não uma varredura.

---

## Como está estruturada

Três camadas, com custos deliberadamente diferentes.

**1 · Decisão** — sempre à mão, ~3,7k tokens

| Arquivo | O que tem |
|---|---|
| `SKILL.md` | as 12 leis que atravessam todos os capítulos, os 13 números que se sabe de cor, roteador por sintoma e índice de tópicos |
| `cheatsheet.md` | as réguas que **decidem**: validar, matar, escalar, quanto custa testar, o que quebra a operação, diagnóstico por sintoma |

**2 · Navegação** — sob demanda

| Arquivo | O que tem |
|---|---|
| `indice-padroes.md` | os 187 padrões nomeados, cada um apontando para o arquivo onde está |
| `fontes.md` | quem é cada um dos 216 convidados: credencial, faturamento e episódio |

**3 · Profundidade** — sob demanda, 8 capítulos em 35 arquivos

```
referencias/
  01-metricas-vsl/      conversão, retenção, play rate, duração, testes de player
  02-metricas-funil/    ROAS, CPA, CPC, IC, ticket, upsell, recuperação, margem
  03-estrutura-vsl/     lead → história → mecanismo → oferta, quiz, prova, pós-pitch
  04-copy/              pesquisa, one belief, pontos lógicos, sofisticação, revisão
  05-ads-criativos/     hook × body, formato, avatar, lateralização, espionagem
  06-trafego/           estruturas de teste, escala, contingência, tracking, Google
  07-hacks-ofertas/     validação barata, esteira de ascensão, preço, gringa
  08-operacao/          contratação, cultura, metas, cadência, delegação, carreira
```

Cada capítulo tem os mesmos quatro arquivos: `padroes` (o consenso, com quem sustenta),
`benchmarks` (tabelas de métrica → valor → quem → contexto), `arsenal` (táticas por
convidado) e `divergencias` (onde os operadores se contradizem — é onde mora o discernimento).
Nos dois capítulos mais longos, `padroes` e `arsenal` vêm partidos em `-1` e `-2` para que
nenhum arquivo passe de ~13k tokens numa leitura.

### A decisão de design que importa

**Os números e as atribuições foram preservados literalmente.** Um resumo bem-comportado
transformaria

> `Infoproduto BR "abriu bem" | 2% (1,5% promissora; dias de 4%) | Felipe Ferreira`

em *"conversão saudável fica em torno de 2%"* — correto e inútil. Quando você precisa saber
se o seu 1,4% é bom, a resposta está no número com o nome ao lado, não na média. Por isso a
síntese ficou restrita às duas primeiras camadas; a terceira preserva o texto.

---

## Instalação

O repositório **é** a skill. Clone direto para a pasta de skills do seu agente — a pasta
precisa se chamar `vturb`, que é o nome declarado no frontmatter:

```bash
# Claude Code
git clone https://github.com/Anselmofilho/ouro-vturb-skill.git ~/.claude/skills/vturb

# GitHub Copilot CLI
git clone https://github.com/Anselmofilho/ouro-vturb-skill.git ~/.copilot/skills/vturb

# Amp
git clone https://github.com/Anselmofilho/ouro-vturb-skill.git ~/.agents/skills/vturb
```

Reinicie a sessão do agente (no Copilot CLI, `/skills reload`). Para atualizar:
`git -C ~/.claude/skills/vturb pull`.

## Como usar

Pergunte em linguagem natural — a skill ativa sozinha em assunto de marketing direto, ou
chame por `vturb`:

```
1,4% de conversão em VSL é bom?
que ROAS esperar quando a operação escala?
minha VSL retém bem e não vende — onde eu mexo primeiro?
quanto o upsell deveria pesar no meu faturamento?
quando matar um criativo em vez de só reduzir a verba?
o que o material diz sobre order bump?
quem é o Jon Benson?
onde os operadores discordam sobre tamanho de lead?
```

As três últimas mostram os modos de entrada: por tópico (índice), por pessoa (`fontes.md`)
e por controvérsia (`divergencias`).

---

## Regerar a partir do PDF

`build/` tem os scripts que produziram os arquivos de referência a partir do PDF —
de-hifenização, remoção de cabeçalho e rodapé, fatiamento por capítulo × seção e montagem
do índice. Servem para transparência e para regerar tudo caso saia uma versão nova do
documento:

```bash
pdftotext -layout "ouro vturb.pdf" ouro.txt
python3 build/preparar_vturb.py ouro.txt referencias
python3 build/indice_padroes.py
```

Os scripts dependem dos offsets de linha desta edição do PDF; para outra versão, ajuste o
mapa `CAPS` no topo de `preparar_vturb.py`.

---

## Origem e créditos

O conteúdo vem do documento **"Ouro VTurb"**, compilado em agosto de 2026 a partir das 165
entrevistas do canal **VTurb** — *Segredos da Escala* / *Scaling Secrets*, apresentado por
João Campos — e atualizado em dezembro de 2026 com mais 18 episódios (#167–#185) e depois com os #186–#187,
totalizando 185 entrevistas. O crédito pelo material é integralmente do canal, dos 216
convidados que dividiram seus números e de quem compilou o documento.

Este repositório **não produziu o conteúdo**: ele reestrutura o documento em camadas para
que um agente consiga consultá-lo sem carregar as 327 páginas. Se você compilou o Ouro
VTurb ou representa o canal e quer que este repositório saia do ar ou receba outro crédito,
**abra uma issue** — atendo na hora.

## Licença

A licença MIT em `LICENSE` cobre **apenas os scripts em `build/`**.

O conteúdo dos demais arquivos (`SKILL.md`, `cheatsheet.md`, `indice-padroes.md`,
`fontes.md` e `referencias/`) deriva do documento original e **não é de autoria deste
repositório** — não está sendo licenciado por ele, e os direitos permanecem de seus autores.
