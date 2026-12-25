# Cheatsheet — as réguas que decidem

Só o que responde uma decisão. Definição de termo está em `indice-padroes.md`;
a tabela completa com todas as fontes está em `referencias/*/benchmarks.md`.

---

## 1. A VSL abriu bem? (validar ou matar)

| Sinal | Morre | Otimizável | Escala | Topo |
|---|---|---|---|---|
| Conversão em frio | <0,5% | 0,5–1% | 1,5–2% | >3% (raríssimo) |
| Retenção 1º minuto | <50% | 50–60% | 60–70% | 80%+ |
| Retenção até o pitch | <13% | 13–20% | 20–30% | 35–40% |
| Play rate | <60% | 60–70% | 70%+ | 90%+ |
| Hook rate do criativo (3s) | <40% | 40–50% | 50–65% | 70–80% |

- **Toda oferta de múltiplos 7 dígitos do Felipe Ferreira convertia >2%.** No info BR: 2% = "abriu muito bem", 1,5% = promissora.
- **Nunca compare retenção entre durações diferentes.** VSL de 15 min tende a ~30% no pitch; de 1h, ~10% (João/VTurb).
- **Retenção não valida nada.** Rubens Araújo escalou a US$10M/mês com 7,5% no pitch; lead de 13% já venceu lead de 21%. A métrica que decide é venda/ROI.
- **Conversão sem o custo do tráfego não julga a VSL.** 1% com CPC de R$0,70 escala a R$200 mil/dia; 4% com CPM de R$220 não escala (Gustavo Lopes, #174) — ver Padrão 21 do Cap. I.
- **Conversão sobre quem chegou ao pitch: 10% a 14% no ticket R$297; 5% é ruim** (Lucas Ramos, #178).
- **Com quiz antes da VSL, play rate de 95%+ é o esperado** (95–97% — Nathan Fuchs, #185; 98% — Rodrigo Krueger, #182).
- **Hook rate: explicite o denominador.** 3s ÷ alcance (40–50% bom, 30% OK — Rodrigo Krueger, #182) não é a mesma régua que retenção nos 3s ÷ impressões.
- **Retenção com pouco volume mente:** 70% com 100 views achata em 1.000+ (Iuri Meira). Estabiliza com 50–100 mil plays.

## 2. Vale escalar? (ROAS e custo)

| Régua | Valor | Fonte |
|---|---|---|
| ROAS de operação escalada | **1,8–2,0** (cai conforme sobe a escala) | João Campos, Pedro Andrade, Igor Neves |
| Piso pra escalar | 1,8–2,0 (descontado chargeback e produto) | Arthur PC |
| Zona-armadilha | **1,3–1,4** — boa demais pra matar, ruim demais pra escalar | João Campos |
| Nunca escala | 0,8 na largada | João Campos |
| ROAS no teste (antes de escalar) | 3–4 | João Campos |
| Custo por initiate checkout | **10–20% do ticket** | Thiago Roas |
| Custo do tráfego = % do front | 50–60% (perpétuo 40–50%) | João Campos |

**Escala derruba ROAS e isso é o esperado.** Quem roda 2,0 a 7 dígitos/mês rodava 3,5 a R$100k/mês. Jogo do lucro absoluto > jogo do ROI.
- **Em Advantage/Andromeda, o teto do CPA é 10% do ticket** (Ruy Guimarães, #172).

## 3. Quando matar, quando cortar, quando dobrar

- **Reduzir antes de matar:** CPA 30% acima do ideal → corta só ~10% da verba. Corte de −30% por vez; recuperou → volta +30%; 2 cortes sem melhora → mata (Pedro Andrade).
- **Escala por fases (Vitor Nascimento, #187):** orçamento = CPA real × 50 eventos ÷ janela (14d → 7d → 3d → 1d); primeiro aumento só após 7 dias de CPA saudável, +30% a cada 48h até R$4 mil/dia e no máximo +R$1 mil/48h acima disso; CPA ideal = ticket médio ÷ 2, recalculado todo mês. Cost cap só no nível 4, em campanha nova.
- **Bid cap testa e escala em nutra/info em dólar (Paulo Ursini, #186)** — campanha nasce com US$10 mil e escala com US$100 mil subindo o bid — contra a régua de que bidcap trava (Luan Chendes, #168) e só preserva ROAS (André Xavier, #183). Divergência aberta no Cap. VI.
- **Escala vertical:** dobra e lê a janela de 2–3h olhando vendas *do horário* (Denis Pereira). Choque de orçamento mata a campanha. Não corte antes de fechar a janela de conversão da VSL (1–2h — Luan Chendes, #168); André Xavier (#183) escala em degraus semanais de R$500 às sextas.
- **Régua de corte por dia** (Eduarda Bach): dia 1 só coleta; dia 2 sem venda morre; dia 3 exige ROI ≥1,5; dia 4 pré-escala.
- **Descarte por caixa:** ~20 tickets em tráfego sem resultado (10 no teste + 10 na pré-escala) — Pedro Andrade / João Campos.
- **Oferta morta:** 2 remessas (50 ads) sem ROI (Rubens Araújo). 50 criativos sem sinal = larga a oferta (Arthur PC).
- **"3 é validado":** 1 venda é sorte, 2 é coincidência, 3 é validado (Davi Meurer).

## 4. Quanto custa validar

| O quê | Custo | Fonte |
|---|---|---|
| Low ticket BR | R$100–500 | Davi/PH, João Campos |
| Funil de VSL BR | R$2–3 mil (EUA ~3×) | Tiago Filemon, Filipe Santana |
| Criativo BR / EUA | ~R$1.000 / R$800–1.500 | Guilherme Karkling, Lucas Nóbrega |
| Oferta EUA | US$3–5 mil em 3–4 dias, 50–80 criativos | Rubens Araújo |
| VSL descartada (custo aceito) | ~R$10 mil | Felipe Ferreira |
| Caixa mínimo produtor EUA | R$70–200 mil | Diogo Gomes, Felipe Ferreira |

**Orçamento de teste se mede em tickets, não em reais:** meio a 1 ticket por criativo/dia, 2–3 dias. Vitor Nascimento (#187) dilui o mesmo 1 ticket: 1/3 do ticket/dia por criativo por 48–72h, subindo na véspera do melhor dia, promoção só com 5 vendas (3 já leva, 1 é acaso).

## 5. Taxas de acerto (o jogo é portfólio, não pontaria)

| O quê | Acerto |
|---|---|
| Ofertas | 10–30% |
| VSLs | ~30% no topo, 10–20% na média |
| Criativos | 1–2 em 10; 30 testados → ~8 vendem, 1–2 escalam |
| Variações de um vencedor | 1 em 5 (os 20% pagam 10× os outros) |
| Microlead (por copywriter) | ~33% (1 validada a cada 3) |
| Contratação de copy | 15 contratados → 1 muito boa + 1 mediana |
| Assertividade de copywriter (ads com ao menos 1 venda) | piso 50% (Luan Chendes, #168); Amanda Khayat 80% |

Ninguém resolve isso acertando mais — resolve validando mais barato, matando mais rápido e tendo a próxima na fila.

## 6. Backend: onde mora o lucro

| Item | Régua |
|---|---|
| Upsell = % do faturamento | **30–35%** — medido por contribuição no ticket médio, **nunca** por taxa de conversão |
| Upsell 1 / 2 / 3 | 20–40% / 10–15% / ~5% |
| Preço do upsell | 2,5–3× o front |
| Order bump | 30–40% de take; R$57–97 (a "regra do 1/3 do ticket" não existe) |
| Recuperação de vendas | **+15% a +40%** de faturamento — lucro puro sobre tráfego já pago |
| ROAS por camada | só front 1,6–1,7 → +upsell 2,2–2,4 → +5 ascensões 3,2–3,3 (Lucas Ramos) |
| Meteórico / base | ROAS ~10, teto R$20–30 mil de investimento |

**Vendas perdidas no funil: ~50%** (abandono, Pix emitido, cartão recusado). Recuperação de carrinho converte 60–75%, pagamento recusado 80–90% (Morgana Kayser).
- **Upsell não é o próximo passo: é facilitador ou aproximador da mesma promessa** (Gustavo Lopes, #174; João Tafuri, #175).
- **Escale pelo que o cliente gasta nos primeiros 7 dias, não pelo ticket médio do front** (Nathan Fuchs, #185 — R$650 de R$800 de LTV em 7 dias).

## 7. O que quebra a operação

| Risco | Número |
|---|---|
| Reembolso + chargeback **EUA** | 15–20% (diabetes ~20%, ED 7–8%) |
| Reembolso + chargeback **Brasil** | 3–5% |
| Margem líquida saudável BR | ~30% |
| Margem nutra gringa | 10–20% (>20% = mês excepcional) |
| Allowance da plataforma | 10–15% preso por ~90 dias |
| Conversões perdidas sem tracker | 25–60% — o gerenciador mente |

95% do mercado brasileiro quebrou quando o chargeback chegou, ~6 meses depois da escala (João Campos).

## 8. Diagnóstico por sintoma

| Sintoma | Onde está o problema | Ler |
|---|---|---|
| Play rate baixo | headline sobre o player, thumbnail, autoplay | ch01 |
| Despenca no 1º minuto | lead / microlead / congruência com o criativo | ch01, ch03 |
| Cai no meio do vídeo | miniganchos/fascinations nos pontos de queda do gráfico; cortar o trecho (+15% de vendas — Jairet Crum) | ch01 |
| Retém e não vende | close e pós-pitch (2ª maior alavanca depois da lead) | ch03 |
| Converte e não lucra | ticket médio e backend, não a VSL | ch02, ch07 |
| CPC/CPM subindo | criativo, não segmentação — o criativo é o público | ch05, ch06 |
| CTR alto sem venda | clique desqualificado; clickbait sem contexto | ch05 |
| Campanha morreu do nada | conta de anúncio (teste sempre em 2+) | ch06 |
| Números não batem | tracker/UTM, não o gerenciador | ch06 |

## 9. Ordem de alavancagem (onde mexer primeiro)

1. **Formato** — trocar dá 2–3×; melhorar copy dá incremento
2. **Lead / microlead** — 80/20 da VSL; troca já levou funil de R$90k → R$500k/dia
3. **Criativo** — anúncio > lead > headline (Alexandre & Lucca)
4. **Close / pós-pitch** — 0,7% → 2% registrado
5. **Player** — headline no player +15 a +52%; rosto humano ~+100%; vertical +51 a +100%
6. **Preço** — a alavanca mais barata e menos testada

Nunca mexa no mecanismo validado. Troca-se lead, gancho e formato.
