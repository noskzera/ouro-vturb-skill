# Cap. VI — Tráfego · Arsenal

Táticas por convidado, com atribuição. Números e “hoje/agora” são do período de cada relato —
conferir a regra vigente antes de aplicar. Detalhe completo nos arquivos no fim; divergências
marcadas (ver `divergencias.md`).

## Meta — estruturas e leilão

- **Bid cap (limite de lance) com orçamento total, não diário:** não gasta em criativo ruim e
  joga volume; para escalar, diminui o prazo da campanha (30→20 dias) — “é o que os gringos
  mais têm feito” (Kauê Pugliese). Estrutura Black Shark: uma campanha bid cap com o máximo de
  criativos até estourar o limite, sem duplicação; o orçamento vira declarativo (US$100 mil/dia
  declarados, gasta 15–70 mil conforme o dia) e funciona como alarme — checkout caiu, a campanha
  para de gastar; raríssimo fechar dia negativo. Conjunto que empata → baixa o bid do conjunto
  inteiro (Hugo e Derlan). “Muita gente tá usando bid cap agora” (Otaviano Assis).
  **Divergência:** para Luan Chendes (#168), bidcap “nunca trouxe escala pra gente, nem seis
  dígitos” — dá estabilidade/previsibilidade, mas trava; CPA desejado escala melhor.
- **CBO 1-5-1:** o Facebook divide o público em clusters; 5 conjuntos idênticos aumentam a
  chance de cair num cluster bom e o CBO concentra ali. Hack: retestar em 1-5-1 criativos que não
  validaram em outra estrutura — “é batata”. Nunca mais de um criativo por conjunto no teste: o
  algoritmo dá orçamento ao que dá mais clique, não ao que converte (Pedro Andrade). ABO no teste
  divide igual e isola (Davi e PH; Igor Neves: “no CBO você não sabe se o conjunto é campeão ou
  só gastou mais”).
- **Leilão:** duas variáveis — engajamento do criativo e lance; bom engajamento = leilões mais
  baratos (Pedro Andrade). “O orçamento também é uma métrica”: testar 100/300/500/600/800/1200
  como variável (Eduarda Bach), validar o orçamento de subida e padronizar (Davi Meurer);
  orçamentos diferentes de propósito (R$300/400/500) caem em leilões diferentes (Lucas Rego).
  Quem converte mais domina o leilão (Gabriel Covolan); a plataforma prioriza os melhores leads
  para quem põe mais dinheiro há mais tempo — plagiadores “nem fazem cócegas” (Arthur PC);
  first-mover surfa a trend e escala antes de os copiadores aguentarem o leilão (Angélica
  Furtado).
- **Advantage+:** escala “disparado”; publicou, não mexe mais. Segunda etapa: duplicar com limite
  de custo próximo do ticket médio do funil (front R$297 + upsell R$600 → ticket ~R$380 → limite
  R$280–300; guloso não gasta) e “sentar o dedo” (Thiago Roas). Vira depois do dia 3–4 (Pedro
  Andrade). Posicionamento sempre automático; desligar “otimizar destino do site” (PH); “Limitar
  Mais Alcance” para travar gênero (Davi e PH).
- **Estruturas nomeadas (Cadu Neiva):** CLUSTER, MIX, TORRES, BIG, MEGAZORD (definições no
  detalhe). 5 fases até 6 dígitos: criativo → público → página → teste de escala → escala.
- **Regras/automação:** semáforo (vermelho pausa, amarelo espera, verde duplica; gastou 1 produto
  sem vender → pausa) gerencia 200 conjuntos (Julio Mulati). Contraponto: regra não tem tempo de
  tela nem vê checkout instável (Dairo Júnior / Pedro Andrade).
- **Imagem e texto:** imagem só para o scroll e copy inteira no texto do anúncio — a
  Meta acha o público pelo texto; migrar o teste para ABO nessa lógica cortou o custo de teste em
  2/3 (metodologia Jason Kutasi, ~US$350M, 80% em imagem; via Dairo Júnior / Pedro Andrade).
  Imagem voltando em 2026: aprova rápido, preserva a conta, ROAS maior (Otaviano Assis).
  Taxonomia: VENCEDOR (escala), VENDEDOR (mantém), RUIM (desativa mesmo empatando) (Paulo
  Henrique). Ad que não gasta realmente não performa — teste grátis via ECTR/ECVR (Anacleto).
  Demais hacks (entrega acelerada, 16+, estados, interesses, score): detalhe Meta.

## Advantage/Andromeda e gestão por IA (Ruy Guimarães, #172)

- **Andromeda é o motor** (algoritmo + hardware com a Nvidia) que ranqueia milhares de criativos
  até o melhor para cada pessoa; **Advantage é o tipo de campanha** (automações de orçamento,
  público, criativos e entrega no nível do conjunto). “A melhor maneira de usar hoje é criar
  campanhas Advantage com público aberto.”
- **Públicos de sugestão no nível do conjunto** (clientes, compradores, participantes de
  lançamento, engajados), não na configuração de publicidade (só relatórios). O Facebook entrega
  primeiro para os de sugestão e depois expande para aberto — “o novo lookalike”. Conferir nas
  colunas de detalhamento para quem entrega; “o suprassumo é aquele criativo estar vendendo para
  novos públicos”, com alcance incremental.
- **Líder vendedor × ímã × clicador:** o Advantage elege um líder; ímã/clicador gera clique e
  impressão sem initiate checkout. Matar ímã/clicador o mais rápido possível para eleger novo
  líder, até achar o vendedor — com regras de métrica pré-estabelecidas de quando matar.
- **Régua da morte e da vida:** skills no Claude com regras de desativar (morte) e otimizar/
  escalar (vida); 70+ skills, análise de horas em ~5 min, gestor 90% do tempo no Claude via MCP.
  CDP próprio: antes de matar um criativo, ver se ele assistiu a venda de outro (virou o C Leads).
- **Conteúdo filtra o público:** descoberta/relacionamento para topo de funil, base de video view
  95%, depois conversão para essa base + remarketing. “Hoje o que filtra o público é o próprio
  conteúdo, não é a segmentação.” Gestor que só faz tráfego “vai ganhar pouquíssimo”: tem que
  avaliar página, VSL, criativo e copy — “80% do resultado dele não está no gerenciador”.

## Sistema de 3 contas, limite de lance e orçamento total (André Xavier, #183)

- **3 contas, sem misturar estruturas:** (1) limite de lance — validação e preservação de ROAS;
  (2) CBO Advantage — escala controlada; (3) orçamento total — escala anticrise.
  Nunca misturar outra estrutura na conta de limite de lance: “o Meta vai diminuir o investimento
  no limite de lance, porque ele não quer que você controle ele.”
- **Validação:** CBO (1 campanha, 1 conjunto, todos os criativos, mínimo 15) + ABO (1 criativo
  por conjunto), ambas com limite de lance = ticket e orçamento de R$1.000; rodar 2 dias sem
  mexer; ajustar o limite para R$10 acima do maior CPA. “Limite de lance não é para escalar, é
  para preservar meu ROAS” — no pior caso empata. Se não gastar no limite, o criativo é ruim:
  “sempre que tentei isolar/forçar, tomei prejuízo.”
- **Pré-escala:** no conjunto que vendeu, subir o orçamento (R$1.000 → R$50 mil → R$100 mil)
  mantendo o limite; ao bater o teto de gasto diário, ir para as outras contas. Toda sexta, nova
  campanha ABO com a leva da semana no limite validado; contas chegam a 50 campanhas ativas.
- **Escala CBO Advantage:** 1 campanha, 1 conjunto, só os melhores criativos (10+ vencedores, do
  maior lucro para baixo). Começar com R$1.000 e aumentar R$500 toda sexta até o teto. CPA
  estourou por 2 dias → voltar ao degrau anterior; continuou → diminuir até morrer. Redução no
  mesmo dia em que piorar; otimização a cada 2 dias olhando os últimos 7.
- **Orçamento total (lifetime):** orçamento de 6 meses (ex.: R$1 milhão) com o limite validado —
  o Meta considera o total no leilão e você ganha de quem usa diário. Na sexta, encurtar o fim
  para 5–7 dias (força gasto no fim de semana); na segunda, voltar para 6 meses; mexer só no
  período não volta ao aprendizado. Perto do fim, somar orçamento e estender em vez de desligar.
  **Nunca sem limite de lance** (primeira tentativa dele sem: R$50 mil de prejuízo). Primeiro
  teste: gasto diário atual × 6 meses; se não gastar ao encurtar, +R$5–10 no lance no próximo fim
  de semana.
- **Anti-sobreposição:** (1) domínio novo + link de checkout novo por conta (mesmo pixel pode
  ficar); (2) se o custo seguir alto, alongar o criativo (fundo preto + 1 min, reloginho no fim)
  para virar ID novo. “Onde o criativo nasce é onde ele tem mais resultado” — não duplicar o
  mesmo criativo em várias campanhas.
- **Configuração de publicidade por conta:** público engajado (checkout) e comprador (Purchase);
  o aprendizado passa a nível de conta — “tira essa aleatoriedade”. Converge com os públicos de
  sugestão de Ruy (#172), aqui a nível de conta.
- **Primeiro × último clique:** escalar o criativo do último clique e manter o do primeiro ativo
  no mesmo orçamento — não aumentar o do primeiro (o CPA estoura) e nunca desligá-lo.
- **Rejeição em 2026:** eleição estreita todas as políticas (liminar do STF); manobras citadas:
  copy com IA para achar o trecho que caiu, catálogo, BM de backup aquecida. Atualização: testar,
  docs do Meta, X (“media buyer”).

## Google / YouTube

- Estrutura 1-1-1 no YouTube (Lucas Rego); Geração de Demanda obrigatória desde ~mar/2025,
  Maximizar Conversões e CPA Desejado; target CPA sempre, nem 3–4x alto demais (R$400 = 2x foi o
  breakdown ideal). Nicho sensível: abrir com US$1.000–1.500 de CPA e orçamento alto assumindo
  que a conta cai (Lucas Rêgo).
- **“Deu sinal”:** oferta que empata no Facebook com ~R$50K vai para o Google — CPC é metade, o
  que empata lá dá lucro; oferta nível B escala no Google (Denis Pereira). Validar criativo no
  Facebook, nunca no Google (teste lá arrisca a conta e exige ~10 contas — Sarah Lima / Denis
  Pereira). Expansão: Facebook → Google search + YouTube → native (Lucas Nóbrega).
- Escala no YouTube é empilhamento, não orçamento; ao duplicar, subir o vídeo de novo (nova
  URL/ID) entre canais (Lucas Rego). Anúncio produzido demais vai para o display e queima verba —
  o que roda é o caseiro de celular em pé (Thiago Lucena / João Campos). Criar públicos de
  visualização já (populam retroativo 30–60 dias — Mateus Dias). MCC master com sub-MCCs evita
  queda em cascata (Sarah Lima). Display, aprovação e demais itens: detalhe Google.

## Native (Taboola/Outbrain/MGID)

- **Conta gerenciada** aprova em ~20 min via chat, blacklist de 1.200–1.500 e whitelist “top
  publishers de Nutra”; self-service trava em US$10 mil e negativa só 600 publishers (Marcelo
  Ornelas). Anthony Carreiro (#170): gerenciada tem os mesmos publishers premium para todos, sem
  aquecimento; subcontas infinitas dentro dela; conseguir via gerentes no LinkedIn/WhatsApp/
  e-mail ou alugar subconta de agência (5–10% do spend); self-service vira gerenciada com
  ~R$50–60 mil de gasto.
- **Bids:** bid control valida, max conversions escala (Marcelo Ornelas); Carreiro usa Max
  Conversion com CPA alvo 100%, com postback S2S do RedTrack. Benchmark citado: mobile nutra
  US$0,25, desktop 0,40–0,50; bidar levemente abaixo do actual CPC; nunca pular CPC de 10 para 15
  centavos de uma vez (Rodrigo Dias). CPM = CPC × CTR define posição no feed — topo converte
  mais, como retenção de VSL (Guilherme Campos).
- **Publishers:** bons EUA — Yahoo, AOL, CBS, ABC, ESPN; BR — TV Foco, MSN, ND+, Metrópoles;
  curadoria é por produto. Taboola: diminuir lance do site ruim, não bloquear; Outbrain: pausar
  a seção. Erro nº 1: segmentar por SO — só mobile × desktop (Kaio Larroque).
- **Operação:** aba “real time” sempre, F5 de 15 em 15 min — “é day trade” (Guilherme Campos /
  Marcelo Ornelas); nunca mexer intraday na campanha em si (Kaio Larroque). Campanha de teste
  separada, mas o validado não migra — a de teste vira escala. Uma campanha por subconta
  (Carreiro: duas na mesma subconta batem uma na outra); desktop = poucas campanhas grandes,
  mobile = muitas pequenas; iniciante começa no desktop. Setup de validação do Carreiro: 1
  oferta, 1 presell, 1 campanha, 5 imagens + 3 headlines = 15 anúncios; otimizar publishers de
  manhã removendo só os ruins que gastaram, bons só depois das 16h. “Se gastou em Yahoo, MSN, CBS
  e não vendeu, é o criativo ou a presell.” Headline segmenta, imagem sobe CTR (Ton Baralde).

## TikTok e Pinterest

- **TikTok:** Smart = Advantage+ (não cria conjuntos); não testar direto na Smart (concentra no
  maior CTR — “a ABO pega água suja, a Smart só colhe água limpa”, João Lucas), mas Smart aprova
  criativo sensível melhor (Henrique Paixão); Smart 1-4 funciona, 6+ ads deu ruim (Anacleto).
  Bid cap só com pixel aquecido e criativo validado, startando US$400–500 (Henrique Paixão /
  Anacleto). Janela de atribuição: 1 dia teste, 7 dias constância. Pixel compartilhado é
  irrelevante — inteligência fica na conta (João Lucas / Anacleto). Não segmentar em conta nova
  (split só depois de US$5–10 mil gastos). TikTok atinge todo mundo em 3 dias e morre (Bruno
  Simantob); não vendeu ticket R$1–2 mil, serve de minério de ganchos (Leonardo Tabari); Kwai
  vende “inacreditavelmente bem” para nutra (Lucas Nóbrega).
- **Pinterest (Duda Serenine/Serenini):** só conversão para frio; domínio próprio obrigatório;
  keyword na headline rankeia; salvamento derruba CPM. Diagnóstico: impressão baixa = keyword;
  sem clique = descrição; clique sem venda = página.

## Contingência e infra

Registro do relatado, não recomendação. Cloaker padrão citado: White Rabbit (também split A/B);
trocar destino sem cloaker é o que mais derruba conta (Alex Nosse). Anti-detect + proxy + 5G;
mesmo Wi-Fi em todos os perfis = ban (Eduarda Bach). Aquecimento de 20 dias era regra do mercado;
Iuri testou 5, depois 2 — não caía. Contraponto white: empresa na headline, logo no vídeo, rosto
real (João Campos); ROAS 1,8 por 6 meses > ROAS 5 (Pedro Andrade); Facebook bane IA malfeita, não
IA (Gabriel Figueiredo). “Voltar conta é o jogo”: 90% das quedas por orçamento voltam (Sarah Lima
/ Denis Pereira). Google: não mexer em domínio/página de conta rodando (Lucas Rêgo / Sarah Lima).
Farm, fingerprint e tiers: detalhe contingência.

## Times, gestão e rotina

- Quem sobe não é quem analisa — o 80/20 é decisão (Thiago Lucena); júnior sobe, sênior escala
  (Pedro Andrade); evolução do gestor é virar CRO (Bruno Simantob). Feeling é ~40% e se treina
  com tempo de tela (Lucca Cristovam). Não delegar o 80/20 em projeto novo (Boaz e Cauê).
- Rituais: sprint de segunda, weeklies por fonte, frame fecha domingo (Hugo e Derlan).
  Relatório semanal de criativos: fora da curva (≥10% do gasto, ROAS ~1,5+), em potencial,
  limitados, deficitários. Diário de bordo manual percebe anomalia no dia 1 (Rodrigo Dias).
  Missão do gestor: máximo de variáveis, mínimo nas ruins, máximo nas boas (Kauê Pugliese).

## Afiliados, e-mail e canais alternativos

- **Afiliados:** milhares rodando — “todo dia eu tô escalado”; comissão atrativa > gestor
  interno; fundo de funil exclusivo do produtor (Guilherme Bifi).
- **E-mail como teste:** validar oferta sem tráfego pago em listas alugadas de 2–3 milhões (cada
  disparo ≈ 10k plays; 5–6 envios para bater controle) (Guilherme Bifi). Sequência PaleoHacks:
  lista interna → teste de ângulos em e-mail → rede de afiliados de e-mail (40 listas) → só então
  pago (Ning Li). Ângulo de e-mail vira criativo de ad e vice-versa (Kyle Dana).
- **Orgânico × pago — divergência:** Impulsionar como maior gerador de audiência qualificada
  (Bruno Tassitani; Leonardo Tabari) contra Élida Dias (“só faz turbinar quem não sabe o que é
  oferta”). Creators derrubam o CPA do pago (Matheus Mota); conteúdo que vira anúncio (Queila
  Trizotti); orgânico alimenta o pago via público de envolvimento (Braz Cardoso, #173) — mas não
  é pré-requisito: 30 dias sem Instagram bateram o ápice (Lucas Ramos, #178).
- **Call/high ticket e local:** Book a Call; sessão estratégica para frio, aplicação direta
  para morno/quente (Cami Figueira). WhatsApp X1 é o melhor começo sem caixa, anúncio já
  qualificando. Local: nunca direto ao WhatsApp — pré-sell mínima fecha o loop do pixel (Gabriel
  Martins). Demais funis: detalhe canais.

## Internacionalização por idioma (Fellipe Ferini, #176)

- Maior arbitragem do DR global, segundo ele: anunciar em espanhol nos EUA — língua pouco
  sofisticada (lingo 2) para quem tem poder aquisitivo. Tier = sofisticação digital do país;
  lingo = sofisticação da língua (lingo 1: português e inglês). Começar pelo espanhol: 500
  milhões de falantes; melhores países Colômbia, Peru, Paraguai, Uruguai, México, EUA e Espanha.
  Ranking de poder aquisitivo: inglês, alemão, francês e espanhol empatados.
- **Dark countries** (tier 3, pagamento muito local): sem o meio local a conversão desaba
  (Moçambique/M-Pesa, Nigéria/Verve e Selar, Polônia/BLIK, Angola/Multicaixa Express — ROAS de 20
  relatado). VSL curta e copy simples bastam; a complicação é sacar o dinheiro. Preço em dólar na
  VSL, moeda local no checkout (aprova mais cartão).

## Decisão, contexto e rotina (#168, #173, #174, #178, #180, #181)

- **Mentalidade ofensiva (Luan Chendes, #168):** fazer mais gols do que toma; prefere mentalidade
  a técnica. Poucas contas/campanhas boas contra volume de contas; teste 1x1, “gol bolinha” só
  com validados, 1-100-1 com criativo validado. Causa raiz derrubando conta de propósito: queda
  de ~50% para 10%. Google: trocar o anúncio antes da rejeição (dois robôs). “Se tem alguém
  escalando é porque tá dando certo.” Primeira semana num projeto: só analisar a jornada.
- **Atacar o gargalo mais barato (Gustavo Lopes, #174):** “o que é mais fácil: 5% de conversão
  numa VSL ou +0,5% de CTR?” Ordem: CPC → connect rate → conversão → ticket médio. “20 segundos
  de coragem”: de R$20 mil para R$100 mil/dia foi pôr dinheiro com o funil estruturado + um
  criativo; o difícil é chegar a R$15–20 mil/dia, depois é replicar.
- **Canais e automação:** media for equity + founder-led growth como canal inicial (Yago Martins,
  #180); contingência/farm é o ponto mais manual e difícil de automatizar no tráfego (Guilherme
  Chagas, #181). Tráfego é “o mais simples e o menos importante” dos pilares: 1-3-1 em CBO,
  público aberto, sem bid/cost cap; o Andromeda até melhorou o resultado (Lucas Ramos, #178).


## Atualização dez/2026 — episódios #186–#187

 • Teste em bid/cost cap com orçamento no talo, passo a passo: 1) uma campanha de teste, vários conjuntos com 3–5 criativos cada; 2) orçamento já nasce US$ 10 mil, no talo — o bid limita, aumentar orçamento depois não faz sentido e perde otimização ("é o bid que manda"); 3) bid começa em US$ 200 e ajusta de 20 em 20 até estabilizar (gastou pouco, sobe 20; gastou demais sem venda, tira 20); cost cap alternativo em US$ 100, que gasta mais rápido que bid cap e "já sai muita venda"; 4) criativo que a Meta não quer entregar nem gasta — esse é o filtro barato que a baiana 1-50-1 não tinha, pois nela gastava um ticket por criativo para testar: "forçar a entrega não é sinal de que vai vender"; 5) vendeu 1 vez → variação (imagem/Higgsfield ou hook/TikTok, ver Cap. V) em conjunto novo na mesma campanha, seguindo o bid da campanha, + campanha de escala paralela com US$ 100 mil ("100 mil dólares") e bid maior que o do teste (exemplo dele: US$ 180 no teste → US$ 280 na escala); "a própria campanha de teste de criativo já escala"; 6) 4 ou 5 vendas ("supervalidado") → baiana 1-200-1 no CBO com bid e/ou baiana tradicional ABO, que aceita até 1-250-1, só em conta já otimizada com muita venda, nunca em conta nova; 7) conjunto que gastou ~R$ 1.000 sem venda → pausa o conjunto, nunca a campanha; o mesmo criativo pode ser testado em outras contas. Bid geral citado: "geralmente a galera coloca de bid US$ 250, US$ 200"; bid excepcional travado em US$ 151 em algumas contas (noutra fala, "um 51" — provável truncamento, registrado como dito) — "gasta relativamente pouco e sai muita venda", em outras contas não gasta nada; "tem conta lá que eu rodo num bid de 400. Não tem nexo". Ressalva de moeda: orçamento de teste "US$ 10 mil", escala "US$ 100 mil" e bid em US$, mas a regra de pausa é "gastou, sei lá, R$ 1.000, não saiu venda" e a baiana ABO é descrita com "R$ 7 em cada conjunto" — registrado como dito, sem converter (Paulo Ursini, #186).

 • Claude como gestor, arquitetura: Visual Studio Code com Claude logado, conversa "infinita", várias abas/agentes; conversa-cabeça de escala com robô de 15 em 15 minutos que só detecta e distribui jobs; conversa de variação só varia; conversa de subida só sobe. Integrações: token do Facebook (todas as contas/BMs — ele usa "80 BMs" e "80 contas de anúncio" de forma intercambiável, sem ficar claro se são 80 de cada ou 80 no total), Google Drive (pasta de criativos), MCP com Higgsfield (variação de imagem/vídeo), Cloudflare (e-mail de agradecimento), rastreamento de vendas pelo próprio Claude (nunca usou GTM; antes, pixel da UTMify). Sobe campanha sem abrir o gerenciador, com segmentação falada (worldwide excluindo países onde a ClickBank não entrega, só mulher, idade, idioma). Análise de conta caída o Claude não faz — ele pede manualmente pelo perfil backup, com documento. Comparação dele: R$ 500 de Claude vs. R$ 5 mil, R$ 10 mil/mês de gestor para o mesmo trabalho de fiscalização/subida (Paulo Ursini, #186).

 • Regras do robô de 15 em 15 minutos: entra nas campanhas, detecta venda, rejeição e gasto sem venda e dispara jobs — vendeu 1 vez, gera variação e sobe conjunto/campanha nova; 4–5 vendas, baiana 1-200-1; conjunto com ~R$ 1.000 gastos sem venda, pausa o conjunto; criativo rejeitado, não força, para e sobe outro. O ciclo de 15 em 15 minutos foi ideia do próprio Claude (ele ia pedir de hora em hora) (Paulo Ursini, #186).

 • Regra só vira automação depois de validada na mão: mentorado aprende fazendo na mão; o que funciona em mais de uma conta vira regra do Claude — "não é qualquer coisa sair virando regra [...] funcionou? É um padrão legal? Top." Ideia nova ele testa manualmente, e só então automatiza. Aprendeu Claude maratonando YouTube e perguntando ao próprio Claude (print de tela: "como resolvo isso aqui?"), sem comprar curso de Claude (Paulo Ursini, #186).

 • Contingência barata e volumosa: só BM verificada sem gasto, em dólar ("para fugir do imposto"), de R$ 400 — compra 10 de R$ 400 em vez de 1 grande; limite sobe rápido usando o talo todo dia e em questão de 1 semana fica altíssimo. Já pagou R$ 10 mil, R$ 15 mil numa BM e "caiu do mesmo jeito"; cita R$ 3 mil, R$ 4 mil, R$ 5 mil como faixa que evita. Liberação de novas contas, como dito por ele ("acho que é US$ 1.000"): 1ª cobrança libera criar 2; gastou US$ 1.000, cria mais 2. Conta é descartável: "caiu uma conta [...] sobe mais 50 contas" (Paulo Ursini, #186).

 • Três perfis de contingência: 1 backup "bonzinho" (de preferência perfil real, ex.: da mãe) com todas as BMs, sem anunciar, para pedir análise; 2 perfis anunciantes "vilões" dividindo as BMs sem misturar (exemplo: 50 BMs = 50 no backup, 25 + 25 nos anunciantes). Aquecimento: duplicar várias campanhas de engajamento antes da campanha de venda para a conta "ganhar moral" e aprovar criativo. Conta nova roda vários produtos; conta otimizada vendendo muito ele evita contaminar com outro produto, pelo risco de rejeição derrubar a conta (Paulo Ursini, #186).

 • Lateralização em tudo e idioma, não país: ~80 BMs/contas, várias ofertas de info e nutra ao mesmo tempo, worldwide, outros idiomas, campanhas de escala paralelas (bid maior + baianas) — "a escala do digital é um garimpo. Você tem que garimpar várias campanhas boas". Oferta americana saturada em inglês vira versão em espanhol para hispânicos nos EUA, italiano, inglês e worldwide; info worldwide sem excluir país, nutra worldwide excluindo países onde a ClickBank não entrega. A mesma oferta e estrutura escalam numa conta e dão prejuízo noutra — "qual a explicação? Não tem": oferta nova vai para várias contas, o que performa escala, o que não performa pausa e fica para outra oferta; criativo 10 vende numa conta, criativo 20 em outra. Estruturas antigas 1-1-4/1-3-1/1-5-1 "não funcionam mais. Torra muita grana"; bid, cost cap ou baiana: "é teste, velho. Você tem que testar para ver o que funciona na conta" — tem conta que não aceita muitas duplicações e cai na baiana (Paulo Ursini, #186).

 • Os 5 códigos da escala, na ordem dele: 1) teste de criativo eficiente; 2) laboratório de estruturas; 3) escala por fases (4 níveis de orçamento); 4) público frio (exclusões desde o teste); 5) ticket médio do funil. A análise concatenada (Cap. V) e o framework de otimização 7/3/1 são peças de apoio, fora dos 5 (Vitor Nascimento, #187).

 • Código 1, teste eficiente em 3 estruturas: a principal é ABO — 1 campanha, N conjuntos (até 200; no 201 teve que criar campanha nova), 1 criativo por conjunto, orçamento de 1/3 do ticket (ou do ticket médio) por dia por criativo (ticket R$ 297 → ~R$ 100/dia; ticket R$ 97 → R$ 33-35/dia), mínimo 48h, ideal 72h (3 dias) — menos orçamento e mais tempo vencem muito orçamento e pouco tempo —, subindo na véspera do melhor dia do funil (ex.: funil forte no domingo → sobe sábado). Alternativas: CBO com mínimo por conjunto (mínimo = 1/3 do ticket, máximo até 1 ticket se a assertividade estiver alta; orçamento da campanha = soma dos mínimos + 50% — ex.: 6 conjuntos, mínimo de R$ 50/conjunto, mínimos somam R$ 300, campanha de R$ 450; 6 criativos × R$ 100 = R$ 600, campanha nasce com R$ 900; teste de 6 criativos em CBO, R$ 450/dia × 48h = R$ 900, por isso CBO não compensa para quem começa) para quando a taxa de acerto sobe e a campanha já nasce de escala; Andromeda 1-1-X (6 a no máximo 12 criativos, 1 ticket/dia na campanha, ex.: R$ 300) para caixa limitado, com risco de gastar num criativo só, e para repescagem. Promoção: criativo com 5 vendas (3 já leva). Diagnóstico: 10 criativos, R$ 2 mil gastos em 2 dias e nenhuma venda de R$ 297 = problema de copy/oferta — "não vai ser trocar para a Andromeda que vai começar a vender com CPA de R$ 50" (Vitor Nascimento, #187).

 • Código 2, laboratório de estruturas: com os criativos promovidos (via post ID, quando não é black), testar estruturas CBO uma de cada vez na conta — economia e evitar sobreposição/concorrer consigo mesmo com o mesmo criativo —, começando pela Andromeda 1-1-X, que "na maioria das vezes funciona", depois mudinho 1-1-1, triple 1 (1-3-1), triple X (1-3-X) e as demais (PDF prometido no episódio com pelo menos 10 estruturas, não transcrito; só essas 4 são nomeadas). Orçamento pelo cálculo de trás para frente, abaixo. Se só 1 de 6 criativos gasta na Andromeda, deixar a que funciona e subir campanha nova com os outros 5 (ou duplicar tirando o gastador), ou isolar os melhores em triple 1. Estrutura validada é por conta: conta nova, laboratório novo; com criativo já validado, começa direto na fase 2 (Vitor Nascimento, #187).

 • Orçamento de trás para frente pelos 50 eventos: orçamento/dia = CPA que você já consegue (média do teste, não o CPA sonhado) × 50 eventos ÷ dias da janela — 50 eventos em 7 dias por conjunto para sair do aprendizado, segundo a documentação da Meta citada por ele. Nível 1: ÷7 e ÷2 (50 vendas em 14 dias, caixa curto; exemplo CPA R$ 100 → ~R$ 350/dia); nível 2: ÷7 (50 em 7 dias; CPA R$ 100 × 50 ÷ 7 = R$ 714,28, arredondado na conversa para "700, mais ou menos"; nasce aqui quem tem caixa); nível 3: ÷3 (50 em 72h; CPA R$ 100 → ~R$ 1.667/dia); nível 4: sem dividir (50 vendas/dia; CPA R$ 100 → R$ 5.000/dia) — o objetivo da gestão é chegar a uma campanha nível 4. Cada nível novo nasce com os criativos provados no nível anterior (5-6 gastando na Andromeda do laboratório), na mesma estrutura validada; duplicar campanha com 1 criativo gastando não resolve. Exemplo dele: 10 Andromedas de R$ 700 = R$ 7 mil/dia de orçamento e "a gente já está fazendo 100 mil por mês, tranquilamente" — não fica claro se os R$ 100 mil são faturamento ou investimento (Vitor Nascimento, #187).

 • Código 3, escala por fases (vertical + horizontal): vertical = primeiro aumento só depois de 7 dias com CPA saudável (exceção: criativo "Messi/Cristiano Ronaldo" entregando metade do CPA ideal em 3 dias), +30% a cada 48h (30% é o número que, testando, não altera a fase de aprendizado; ex.: R$ 1.000 → R$ 1.300) até R$ 4 mil/dia; acima disso, no máximo +R$ 1 mil por vez a cada 48h (ex.: R$ 5 mil → 6 mil), senão reseta o aprendizado. Se o CPA sobe após o aumento, volta ao orçamento anterior. Choque mata: pegar o conjunto de R$ 100 e "colocar um zero" (R$ 1.000) é day trade e mata a campanha — campanha nova já nasce com orçamento alto e estômago para os primeiros dias. Horizontal = novas campanhas da mesma estrutura em níveis maiores + contas em paralelo. A combinação ganha leilão (vertical com ticket médio alto) sem depender de uma campanha só. Erro clássico que ele corrige: mentorado que testa criativo toda semana e nunca sai da campanha de teste — "se o tráfego não evolui, não tem como escalar" (Vitor Nascimento, #187).

 • Cost cap no nível 4, não bid cap: na campanha que já nasce com orçamento alto, usar meta de custo por resultado (cost cap) no CPA ideal (ticket médio ÷ 2): a Meta mantém o custo médio no alvo e gasta mais quando acerta barato (exemplo dele: meta de CPA de R$ 200, venda a R$ 50 libera gastar R$ 400 para 2 vendas); bid cap (limite de lance) trava ao bater no teto. O benefício é segurança — "por que eu vou botar só mil? Bota de 10 [mil]", porque só gasta entregando no CPA. Não introduz cost cap em campanha que vem crescendo; começa campanha nova com ele, já com post ID cheio de inteligência (Vitor Nascimento, #187).

 • Código 4, público frio — valide frio, escale aberto: desde o teste até o laboratório, excluir 4 públicos — seguidores do Instagram (todos, sem tempo), engajamento com o perfil (90 dias), page view do pixel (90 dias) e compradores (90 dias) — para só promover criativo que convence quem nunca viu o expert e para o perpétuo trazer base nova em vez de consumir a do lançamento. Na escala (orçamentos maiores, cost cap), abrir, excluindo só compradores: "se ela achar que tem um cara quente que vai comprar, joga para ele também. É melhor vender do que perder venda". Diagnóstico que ele faz: expert de lançamento que lança VSL de R$ 297 vende 30-60 dias para a audiência, no 3º mês tenta escalar, o CPA estoura ao sair da base e ele conclui que VSL não funciona — era público quente na validação (Vitor Nascimento, #187).

 • Framework de otimização 7/3/1: ler a campanha em 3 janelas sempre incluindo hoje (últimos 7 dias + hoje = dado consolidado; últimos 3 dias + hoje = tendência; ontem + hoje = confirmação). Combinações citadas: 7, 3 e ontem com ROI → aumenta 30%; 7 sem ROI, 3 e hoje com ROI → aumenta 20% se o ROAS estiver bom (ex.: 2,5), senão segura; 7 ruim, 3 ruim, ontem bom → não faz nada, espera encaixar. Pausar só quando a tendência (7 bom, 3 definhando, 24h sem venda) e o tamanho do prejuízo diário não permitem esperar mais um dia; criativo que não escalou vai para repescagem, não para o lixo. Framework completo prometido em PDF, não transcrito — só parte das combinações é descrita (Vitor Nascimento, #187).

 • Post ID como inteligência portátil: levar o mesmo post do teste para laboratório e escala (comentários, engajamento, dados de quem assiste/curte) baixa o CPM e evita começar do zero; só não usa em oferta black que cai (Vitor Nascimento, #187).

 • Contas em paralelo por volume, sem aquecimento: para expert, criar a conta do zero, sem aquecimento ("eu não faço, não aqueço… só começamos"); acima de ~R$ 30 mil de volume (período não dito na fala; antes citou "100 mil, 50 mil" de volume) já abre pelo menos uma conta em paralelo, até 3-4 contas rodando, e a verba migra para a conta com CPA menor na semana. Comprar conta só para quem é "muito black". A contingência dele é não cair: abrandar a promessa para a conta durar — campanha rodando há mais de um ano, com mais de R$ 1 milhão gastos numa única campanha (autocorreção na fala: "mais de 200 mil… não, mais de 1 milhão") — em vez de farm de contas. Frequência da conta acima de 2 "significa sobreposição", leitura dele do resumo da conta (Vitor Nascimento, #187).

 • Hipótese nova toda semana/15 dias, inclusive de público: campanhas rodam abertas (público amplo, posicionamento aberto, Advantage ligado) porque "o Andromeda nada mais é do que a gente ter a segmentação pelo criativo" e os interesses "deixaram de ser atualizados" na documentação da Meta, segundo ele; mesmo assim, testa interesse com verba pequena toda semana/15 dias — "vai que agora voltou". Beta nova não testa de imediato ("você vai achar que não funciona e, quando ela estiver pronta, você não vai usar") nem espera tudo quebrar para testar (Vitor Nascimento, #187).

## Detail Files

- `referencias/06-trafego/arsenal-detalhe-meta-advantage.md` — Meta completo (leilão, estruturas,
  regras, miscelânea de hacks), Advantage/Andromeda e gestão por IA (Ruy Guimarães, #172) e
  sistema de 3 contas/limite de lance/orçamento total (André Xavier, #183) na íntegra. Abrir
  com `muse.read` para o protocolo inteiro ou um hack específico.
- `referencias/06-trafego/arsenal-detalhe-google-tiktok-pinterest.md` — Google/YouTube, TikTok e
  Pinterest por convidado, com display, aprovação, públicos e diagnósticos. Abrir para detalhe
  dessas plataformas.
- `referencias/06-trafego/arsenal-detalhe-native-taboola.md` — native completo: contas, bids por
  publisher, rotina intraday, regras da casa e operação Taboola/Newsbreak (Anthony Carreiro,
  #170). Abrir para operar native ou conferir benchmark/publisher citado.
- `referencias/06-trafego/arsenal-detalhe-contingencia-times.md` — contingência/infra (cloakers,
  fingerprint, farm, recuperação de conta) e times/gestão/rotina na íntegra, como relatados.
  Abrir para esses temas; práticas descritas não são recomendação.
- `referencias/06-trafego/arsenal-detalhe-canais-internacional-decisao.md` — afiliados, e-mail,
  orgânico×pago, funis de call/high ticket e local, internacionalização por idioma (Fellipe
  Ferini, #176) e decisão/contexto/rotina (#168, #173, #174, #178, #180, #181) na íntegra. Abrir
  para caso, número ou variante específica desses canais.
