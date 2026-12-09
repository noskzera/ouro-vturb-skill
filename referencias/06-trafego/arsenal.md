# Cap. VI — Tráfego · Arsenal completo

Arsenal completo (táticas, hacks e detalhes por convidado)

Meta — estruturas e mecânica de leilão
 • Bid cap com orçamento total (não diário): não gasta em criativo ruim → joga volume enorme; pra
  escalar, DIMINUI o prazo da campanha (30→20 dias); "é o que os gringos mais têm feito" (Kauê Pugliese). Estrutura-mestre Black Shark: uma campanha bid cap com o máximo de criativos até estourar o
  limite, sem duplicação; orçamento vira declarativo (US$100 mil/dia declarados, gasta 15-70 mil
  conforme o dia) e funciona como alarme — checkout caiu, a campanha para de gastar; raríssimo fechar
  dia negativo (Hugo e Derlan). Conjunto que empata → baixa o bid do conjunto inteiro (Hugo e Derlan).
  "Muita gente tá usando bid cap agora" (Otaviano Assis). No TikTok: bid cap só com pixel aquecido e
  criativo validado, startando com US$400-500 (Henrique Paixão / Anacleto); método do orçamento
  inflado (Apion/Andrey Lunev): campanha com US$100 mil de orçamento e todo o controle no bid (Anacleto).

 • Lógica do CBO 1-5-1: o Facebook divide o público em clusters; 5 conjuntos idênticos aumentam a
  chance de cair em cluster bom e o CBO concentra ali; hack: retestar em 1-5-1 criativos que não
  validaram em outra estrutura — "é batata" (Pedro Andrade). Nunca mais de um criativo por conjunto no
  teste: o algoritmo dá o orçamento ao que dá mais clique, não ao que converte (Pedro Andrade). Por que
  ABO no teste: divide igual e isola (Davi e PH; Igor Neves: "no CBO você não sabe se o conjunto é
  campeão ou só gastou mais").

 • Leilão: duas variáveis — engajamento do criativo e lance; bom engajamento = leilões mais baratos
  (Pedro Andrade). "O orçamento também é uma métrica": testa iniciar com 100/300/500/600/800/1200
  como variável (Eduarda Bach); validar o orçamento de subida e padronizar (a mesma campanha performa diferente com R$100 vs R$500 — Davi Meurer). Orçamentos diferentes de propósito
  (R$300/400/500) pra cair em leilões diferentes (Lucas Rego). Quem converte mais domina o leilão
  (Gabriel Covolan); a plataforma prioriza os melhores leads pra quem bota mais dinheiro há mais tempo
  — plagiadores "nem fazem cócegas" (Arthur PC); conta gastando R$1M/dia entrega criativo-teste pro
  público certo com mais probabilidade (Luisa Veloso); first-mover: quem surfa a trend primeiro escala
  antes e os copiadores não aguentam o leilão (Angélica Furtado).

 • Advantage+/campanha Advantage: escala hoje "disparado"; publicou, não mexe mais; segunda etapa:
  duplicar com LIMITE DE CUSTO próximo do TICKET MÉDIO do funil (front R$297 + upsell R$600 →
  ticket ~R$380 → limite R$280-300; guloso não gasta) e "sentar o dedo" (Thiago Roas). Configuração
  exigida na conta (Jeoacas). Advantage+ vira depois do dia 3-4 (Pedro Andrade). Posicionamento
  sempre automático; desligar "otimizar destino do site" (manda tráfego pra páginas alheias — PH);
  "Limitar Mais Alcance" pra travar gênero (Davi e PH).

 • Estruturas nomeadas de lançamento: CLUSTER (duplica conjunto na mesma campanha), MIX (junta públicos performando), TORRES (melhores criativos nos melhores públicos), BIG (tudo que performa em
  CBO com CPA alvo), MEGAZORD (MIX duplicada) (Cadu Neiva). 5 fases até 6 dígitos: criativo → público → página → teste de escala → escala; 7 dígitos adiciona 3-4 fases de estrutura (Cadu Neiva).

 • Regras/automação: algoritmo-semáforo (vermelho pausa, amarelo espera, verde duplica; gastou 1
  produto sem vender → pausa) com 200 conjuntos gerenciáveis (Julio Mulati); agente n8n com as regras
  do Dairo (análise 30/15/7/3/1 dias); Calebe demitiu os gestores e roda só com regras do tracker;

  contraponto: regra não tem tempo de tela nem vê checkout instável (Dairo Júnior / Pedro Andrade); Iris
  avisa "mata esse criativo" e sobe criativo via API (Rafael Milagre); futuro: agente que gera 40-50
  criativos, sobe via API e se retroalimenta (Rafael Milagre).

 • Miscelânea Meta: entrega acelerada destravou campanha travada (funil R$800 → R$27 mil — Matheus
  Sanfer); segmentar 16+ com pixel maduro (10+ compras) derruba CPM ("ninguém anuncia pra 16
  anos") (Iago Peixoto); 26 conjuntos, um por estado, cortando os ruins — Sul/Sudeste performam (Iago
  Peixoto; SP ~metade das vendas — João Campos); interesses pouco óbvios (Netflix, café) pra gerar as
  primeiras 50-100 vendas e destravar o público aberto (Arthur PC, via Cacique Ads); farmar o perfil
  pessoal pro nicho por ~3 meses — hierarquia perfil > BM > conta (Iago Peixoto); score da conta via
  inspecionar elemento ("Ads Score", quanto mais perto de 3 melhor) (Iago Peixoto); extensão russa "Tier
  Account Facebook" (tier 2+ = compra/aquece; tier 5 = linha de crédito) (Dairo Júnior); ECTR/ECVR:
  ad que não gasta na campanha realmente não performa — teste de criativo grátis (Anacleto); "hexadecimal": duplicar criativo limitado mudando detalhes pro algoritmo não reconhecer (Denis Pereira);
  reeditar levemente pra "matar o metadado" e repostar por anos (Leonardo Tabari); metodologia Jason
  Kutasi (~US$350M, 80% em IMAGEM): imagem só para o scroll, copy inteira no texto do anúncio — a
  Meta acha o público pelo TEXTO; migrar o teste pra ABO nessa lógica cortou o custo de teste em 2/3
  (Dairo Júnior / Pedro Andrade); criativo de imagem voltando em 2026: aprova rápido, preserva a conta
  e escala com ROAS maior (Otaviano Assis); Instagram vinculado com conteúdo derruba CPA (R$1.000/
  mês pra alguém postar) (Paulo Henrique); anúncio pra WhatsApp: nunca dizer que vai cair no WhatsApp (Fernando Brasão); grupo de WhatsApp com redirect pré-configurado porque lota (Matheus Sanfer); taxonomia: VENCEDOR (escala), VENDEDOR (mantém sem escalar), RUIM (desativa mesmo empatando — leilão contra si) (Paulo Henrique); "reloginho"/histórico de alterações pra engenharia
  reversa dos melhores dias (Davi Meurer; destravou projeto que vários gestores não escalavam); Automify pra ver resultado pós-mudança (Lucas Ramos); ler comentários acha objeção e até botão quebrado
  (Matheus Matuta).

Google / YouTube — arsenal
 • Estrutura e lances: 1-1-1 no YouTube (Lucas Rego); Geração de Demanda obrigatória desde ~mar/2025,
  lances Maximizar Conversões e CPA Desejado (Lucas Rêgo / Denis Pereira); target CPA sempre, nem
  3-4x alto demais (R$400 = 2x foi o breakdown ideal — Lucas Rego); nicho sensível: abre com
  US$1.000-1.500 de CPA e orçamento alto assumindo que a conta cai (Lucas Rêgo).

 • "Deu sinal": oferta que EMPATA no Facebook com ~R$50K vai pro Google — CPC é metade, o que empata lá dá lucro; oferta nível B escala no Google (Denis Pereira). Validar criativo no Facebook, nunca no
  Google (teste lá arrisca a conta e exige ~10 contas — Sarah Lima / Denis Pereira). Fluxo de expansão:
  Facebook → Google search + YouTube → native (Lucas Nóbrega).

 • Escala YouTube: empilhamento > orçamento (Lucas Rego); ao duplicar, subir o vídeo de novo (nova
  URL/ID) e distribuir entre canais — vídeo com muitas views é rejeitado e derruba canal (Lucas Rego);
  display nas Action Campaigns não dá pra desmarcar — se o orçamento vai só pro display, pausa e sobe
  de novo (Lucas Rego); anúncio produzido demais vai pro display e queima verba — o formato que roda
  é o caseiro de celular em pé (Thiago Lucena / João Campos); reprovou/não entrega: 10 variações SÓ de
  edição (às vezes só subir saturação passa) (Alexandre & Lucca); aprovação sistemática: blur, subtitle
  ampliado cobrindo partes sensuais (Gabriel Medeiros); campanha de search R$1-3/dia pra aquecer
  (Lucas Rego); modo especialista destrava tipos de campanha (Lucas Rego); GTM centraliza as tags de

  todas as plataformas, acionadores por URL; bug de tag derruba performance e demora a recuperar
  (Lucas Rego); data-driven vs last click nunca fez diferença real — decisão pelas UTMs na plataforma de
  vendas (Lucas Rego); públicos de visualização do YouTube só populam retroativo 30-60 dias — criar os
  públicos JÁ (Mateus Dias); keyword funcionava, custom intent não, custom audience "dava muito"; 3
  pilares: formato do criativo, arquitetura de públicos, posicionamento (Rodrigo Dias); YouTube foi
  "infinitamente melhor" que Facebook por ~7 meses na operação do Kauê; 90% dos resultados do Álvaro
  hoje (99% em Shorts); YouTube burocratizou (limitação de criativo: ou converte e é limitado, ou passa e
  não converte — Márcio Araújo); "se você faz X no Facebook e X/2 no YouTube, o problema é você" (Alexandre & Lucca); display como fonte principal é raro — "pouquíssima gente faz display", e eles
  escalaram Display/Discovery/YouTube (Ton Baralde); GDN em frio raramente funciona (Rodrigo Dias);
  review com IA no YouTube: "não compre X antes de ver esse vídeo" + link na descrição (Gustavo Cezar);
  Google Shopping com página multi-produto (Gustavo Cezar); suporte do Google (liga e conversa) muito
  superior ao do Meta (João Campos); hack do idioma Portugal: suporte europeu libera limite mais rápido
  (Dairo Júnior — no Meta); MCC master com sub-MCCs e e-mail em domínio corporativo evita queda em
  cascata e recupera contas (Sarah Lima).

Native (Taboola/Outbrain/MGID) — arsenal
 • Contas: self-service trava em US$10 mil e negativa só 600 publishers; gerenciada aprova em ~20 min
  via chat, blacklist de 1.200-1.500, whitelist "top publishers de Nutra" (Marcelo Ornelas); reps comissionados sobre teu investimento — achar no LinkedIn (Marcelo Ornelas); aprovação por revisores
  HUMANOS (Marcelo Ornelas).

 • Bids: bid control valida, max conversions escala (Marcelo Ornelas); benchmark de clique semanal do
  gerente (mobile nutra US$0,25; desktop 0,40-0,50); bidar levemente ABAIXO do actual CPC (Marcelo
  Ornelas); nunca pular CPC de 10 pra 15 centavos — fracionado ao longo do dia (Rodrigo Dias); bid por
  publisher +20-30% no que vende, cuidando do overbidding (soma com o bid da campanha) (Marcelo
  Ornelas); CPM = CPC × CTR define posição no feed (o feed funciona como retenção de VSL: topo converte mais); criativo ruim se compensa subindo CPC (Guilherme Campos); rotina do Guilherme: manhã
  +20% no portal vendendo, almoço +20%, noite +50%; antes de dormir baixa tudo; recomeça o dia em
  R$150-200; quando ~50 portais estão em +100%, sobe o bid na raiz de 2 em 2 centavos (Guilherme
  Campos).

 • Publishers: bons EUA — Yahoo, AOL, CBS, ABC, ESPN; BR — TV Foco, MSN, ND+, Metrópoles (Marcelo
  Ornelas / Kaio Larroque); curadoria é POR PRODUTO: TV Foco era lixo pra Empiricus e ótimo pra nutra
  (Rodrigo Dias + João Campos); no Taboola DIMINUIR o lance do site ruim em vez de bloquear; no Outbrain pausar a SEÇÃO (MSN Esporte etc.) (Kaio Larroque); bloquear demais trava a entrega — baixar o
  CPC a <R$0,06 entrega quase nada (Guilherme Campos); único bloqueio de saída: Mobtech e ramificações (suspeita de bot; R$350 perdidos em 5 min) (Guilherme Campos); erro #1: segmentar por SO —
  separar só mobile × desktop (Kaio Larroque); regra de exclusão: só apps, sites gringos, jogos e mangá
  (Kaio Larroque).

 • Operação: aba "real time" sempre (a aba "dia" atrasa; F5 de 15 em 15 min, "é day trade") (Guilherme
  Campos / Marcelo Ornelas); nunca mexer intraday na campanha em si (Kaio Larroque); CPA subiu um
  dia após aumento → espera mais um dia (pode ser notícia do Neymar mudando o perfil do portal) (Kaio
  Larroque); native é previsível — curva de nascimento, topo e queda visíveis (Kaio Larroque); um flow
  único por produto no tracker (volume concentrado decide mais rápido) (Kaio Larroque); campanha de

   teste separada da escala, mas o validado NÃO migra — a de teste vira escala (Kaio Larroque); campanha "acordou uma merda" → duplicar virgem sem o histórico de otimização e desativar a antiga (Guilherme Campos); regras da casa: máx ~2 campanhas/subconta, 3 anúncios do mesmo anunciante por
   feed, mesmo domínio não repete — escala horizontal com outros domínios/subcontas (Marcelo Ornelas); duplicar vencedora em OUTRA subconta com OUTRO domínio (Marcelo Ornelas); 2-5 campanhas
   novas TODO dia (Marcelo Ornelas); estrutura de 6 criativos = 3 imagens × 2 headlines via "variações"
   (Guilherme Campos); a HEADLINE segmenta o público, a IMAGEM sobe CTR (Ton Baralde); imagens
   "estranhas" ainda funcionam no Outbrain e morreram no Taboola; criativos no Outbrain duram muito
   mais (Kaio Larroque); Taboola tem macros de personalização por cidade ("Pessoas de Florianópolis...")
   (Rodrigo Dias); audiências: "attentive" e "all website visits" em campanhas isoladas; eventos de IC/
   compra têm que ser CRIADOS manualmente no Taboola (Guilherme Campos); um produto por conta de
   anúncio (Guilherme Campos); remarketing com CPC maior (~R$0,35) (Guilherme Campos); funil ecommerce: Taboola → advertorial → interstitial → checkout (Gabriela Lotto); barreira de entrada:
   Taboola mais simples; Outbrain e MGID exigem mais (Guilherme Campos); Propeller Ads: clique baixíssimo, exige conversão via WhatsApp (Fernando Nogueira); OfferVault agrega redes de CPA por nicho/
   idioma (Fernando Nogueira); native cíclico entre Outbrain e Taboola (João Campos).

TikTok — arsenal
 • Smart vs manual: Smart = Advantage+ (não cria conjuntos); CBO manual vira ABO desligando a otimização; TikTok removendo o CBO manual (Henrique Paixão / Anacleto); não testar direto na Smart (concentra no maior CTR; "a ABO pega água suja, a Smart só colhe água limpa" — João Lucas); mas Smart
   aprova criativo sensível melhor (ad pode reprovar ao ir pro CBO isolado) (Henrique Paixão); recomendação de 6+ ads na Smart deu ruim; Smart 1-4 funciona (Anacleto); duplicar Smart boa vale, mantendo
   no máximo 1 dos ads dominantes (João Lucas); janela de atribuição: 1 dia pra teste, 7 dias pra constância (Henrique Paixão); lookalike demora 4-5 dias — manter UMA conta-cofre com todos os públicos e
   compartilhar (Anacleto / Henrique Paixão); pixel compartilhado é irrelevante — inteligência fica na
   CONTA (João Lucas / Anacleto); não segmentar em conta nova (red flag; split só depois de US$5-10 mil
   gastos) (João Lucas); obedecer os popups de recomendação do lápis funciona; pedido de subir
   US$2.000 do nada, não (Henrique Paixão / Anacleto); TikTok atinge todo mundo em 3 dias e morre
   (Bruno Simantob); TikTok não vendeu ticket R$1-2 mil (R$100 mil testados); serve de minério de
   ganchos (Leonardo Tabari); TikTok foi a fonte que mais deu dinheiro no ano da operação do Karkling;
   Kwai vende "inacreditavelmente bem" pra nutra (Lucas Nóbrega).

Pinterest — arsenal (Duda Serenine/Serenini)
 • Só campanha de CONVERSÃO pra frio (nunca alcance); domínio próprio obrigatório pra desbloquear
   conversão (clonar página do produtor e hospedar com pixel/GTM); quiz nativo filtra curioso; Performance Plus disponível; mesmo criativo serve os 3 posicionamentos; bloco premium do feed: ~R$70 mil/
   dia direto com a plataforma; SEO em anúncio pago rankeia (keyword na headline, até 3 no título);
   salvamento derruba CPM (papel do comentário no Meta); pago potencializa o orgânico (pins orgânicos
   passam a vender); dá pra promover pin orgânico que performou; bloqueios raros (falha de pagamento/
   criativo apelativo); conta business nova, ~48h pra entregar; diagnóstico: impressão baixa = keyword;
   impressão sem clique = descrição; clique sem venda = página; "público persona" (lista de palavras que
   o público busca) liberado pra contas parceiras; pixel do Pinterest na Kiwify existe porque ela pediu.

Contingência avançada e infra
 • Cloakers: White Rabbit (Alex Nosse) é o padrão do mercado e também faz split de teste A/B (Pedro
  Andrade / Eduarda Bach); cloaker por fonte no Google é o mais difícil (search/YouTube/PMax/demanda têm bots diferentes) (Alex Nosse); trocar destino de campanha SEM cloaker é o que mais derruba
  conta; trocar COM cloaker preserva a inteligência — "uma das coisas que me fez chegar nos sete dígitos"
  (Alex Nosse); colar o link no Facebook sem publicar já penaliza (50 bots batem na hora) (Alex Nosse);
  BM com 200-250 contas sem limitação construída com cloaker + revalidações dos bots subindo o score;
  contas antigas com score alto aprovam criativos impossíveis em conta nova (Alex Nosse).

 • Fingerprint/perfis: anti-detect + proxy + internet móvel 5G; mesmo Wi-Fi em todos os perfis = cruzamento e ban (Eduarda Bach); AdsPower + proxy + multilogin sem cruzar cartão (Thiago Lucena);
  Dolphin (layout Chrome) no Google (Lucas Rego); 4G era segredo antes de virar mainstream (Alex
  Nosse); fóruns russos/chineses/indianos de Facebook Ads como fonte (achados via Google Tradutor)
  (Kayky Janiszewski); "contingência da contingência": 3 frameworks de farm em paralelo, incluindo um
  sem proxy (Lucas Rêgo); "entende o jogo e quebra a regra": mercado mandava aquecer 20 dias, Iuri
  testou 5, depois 2 — não caía (Iuri Meira); "sobe a campanha primeiro, se preocupa com contingência
  quando for bloqueado" (Jeoacas, que começou em BM velha de empresa de ar-condicionado); BMs premium herdadas de projeto do governo — Lucca rodou tráfego de graça pra ex-empregadora só pra ficar
  com as BMs (Alexandre & Lucca); anti-bloqueio white hat: nome da empresa na headline, logo no vídeo,
  rosto real na página (João Campos, case Neo Life); ads propositalmente não agressivos + criativos white
  duram mais e derrubam menos conta — o gringo busca o criativo de ROAS 1,8 que roda 6 meses, não o
  de ROAS 5 (Pedro Andrade); Facebook bane IA malfeita (lip sync porco), não IA em si (Gabriel Figueiredo); rodando white com perfil de expert forte, Lucas Ramos nunca tomou bloqueio; contas caindo por
  verificação na eleição = ciclo de plataforma (Mateus Moreira); "voltar conta é o jogo — vence quem é
  mais rato": 90% das quedas por orçamento voltam; conta que volta de 1-2 suspensões vem "baluda" e
  dura 2-3 meses; reativa a MESMA campanha e ela volta vendendo (Sarah Lima / Denis Pereira); BM
  sumiu? Abrir em aba anônima antes de assumir hack (bug de exibição com anti-detect) (Dairo Júnior);
  DEC (IA da Meta) atrasa aquecimento de perfil farmado (Dairo Júnior); "account priming": anúncio sem
  relação com o destino gera restrição (Dairo Júnior); aquecer já com o domínio definitivo desde o dia 1;
  dev compra domínios e sobe páginas antecipadamente (Lucas Rêgo); Google hipersensível a estrutura:
  duplicar ad trocando só o domínio = conta caiu em 10 min; não mexer em domínio/página de conta
  rodando (Lucas Rêgo / Sarah Lima); rotina de maturação: entrar 1x/semana em cada conta e mexer em
  algo (Denis Pereira); nichos no Google são cíclicos e "o Google escolhe um nicho pra matar" (ED
  morreu; emagrecimento saturou) (Lucas Rêgo / Denis Pereira); dados conflitantes no cadastro (cartão
  de um, CPF de outro) = bloqueio imediato (Caio Calderaro; hack espelho: titular declarado só precisa
  bater com o cadastro — Thiago Boeira); acessos de computadores diferentes derrubam conta Google —
  call de Zoom com tela compartilhada em vez de acesso (Thiago Boeira); cartão de banco físico, CNPJ
  desde o início, Gmail antigo com histórico (Lucas Rego); Facebook parou de aceitar todos os cartões da
  operação (Conta Simples, PagCorp...) — risco real de infra de pagamento (Arthur PC); limite de gasto
  sobe gastando e pagando direito (Arthur PC); financeiro adicionando crédito 2x/dia em dezenas de
  contas pré-pagas (Matheus Beirão, 2016).

Times, gestão e rotina
 • Papéis: quem SOBE campanha não é quem ANALISA — subir é robótico, o 80/20 é decisão (Thiago Lucena, via Rockembach); júnior sobe setups, sênior escala (Pedro Andrade); 1-2 "gestores de otimização"
   que só analisam e planejam o dia seguinte (Jeoacas); gestor de tráfego é cargo operacional; a evolução é
   virar CRO — "jamais dar 10% da empresa pra quem sobe campanha" (Bruno Simantob); media planning
   vs media buying: o gringo faz forecasting antes; o brasileiro médio é apertador de botão (Antonio
   Carneiro); perfil ideal de gestor: casado, com filho, tranquilo, que não decide sob emoção — a rotina
   exige mexer de 2 em 2h, madrugada e fim de semana (Felipe Ferreira); carreira FEG: júnior (sobe ads)
   → pleno (dono de oferta) → sênior (sugere entre times) (Felipe Ferreira); treinar gestor: gravar a tela
   das decisões de escala do sênior e criar acervo (Felipe Ferreira, via Saraiva); "tráfego é blueprint e
   feeling; feeling é ~40% e se treina com tempo de tela" (Lucca Cristovam); melhores gestores vêm do
   dropshipping (Lucca Cristovam + Arthur PC); comissão progressiva por faixa com ROAS mínimo (Guilherme Karkling); não delegar o 80/20: os sócios fazem copy e tráfego de projeto novo (Boaz e Cauê);
   Anderson nunca conseguiu delegar tráfego (Anderson Freitas); Bruno (CEO) sobe as campanhas da
   Transfer pessoalmente em ~30 min/semana (Bruno Simantob).

 • Rituais: sprint semanal de segunda com métricas comparadas (Alexandre & Lucca; Gabriel Figueiredo:
   segunda alinhamento + quinta 17h produção + testes sex-dom); weeklies por fonte (segunda Google/
   native; terça TikTok/Facebook) (Guilherme Karkling); frame de dados fecha domingo, gestão só na
   segunda, sprint pra semana (Hugo e Derlan); relatório semanal de criativos em 4 categorias: fora da
   curva (≥10% do gasto com ROAS ~1,5+), em potencial, limitados ("mexe na copy e vira campeão"),
   deficitários — categoria geralmente vazia no bid cap (Hugo e Derlan); daily + diário de bordo MANUAL
   de propósito (percebe anomalia no dia 1) (Rodrigo Dias); estrategista posta CPL/CPA/ticket diários no
   grupo (Matheus Matuta); planilha semanal gestor→copy com CTR/CPC/CPA POR FORMATO (Pedro Andrade / Dairo Júnior); head de copy ordena o RedTrack por nomenclatura pra ler resultado por pack
   (Paola Barbosa); comunicação copy↔gestor em tempo real; decisões em trio: head de criativo + head
   de oferta + gestor (Angélica Furtado); TV com campanhas/leads/CPL em tempo real na Empiricus (Bruno Monteiro); registro de testes no Asana vira banco consultável (Rodrigo Dias); lista de teses com
   "nãos" explícitos — proibir não enviesa (Hugo e Derlan); bloqueio de conta reportado na hora (Rodrigo
   Dias); automações: script Python que puxa gasto da API + vendas por nomenclatura e preenche planilha; dashboard de contingência com todas as contas via API; Direct Ads sobe 200 campanhas em 3 min /
   1-50-1 em 23s (Lucas Canavarro / Wellington Costa); Fusion Metrics unifica plataformas + puxa retenção do VTurb via API pra dentro da análise de campanha (Arthur PC); IA pra sazonalidade: jogar dados
   anuais no GPT e achar dias que sempre vendem mal e curvas de morte de produto (Fábio Cavalcante);
   mentalidade de meta: quer R$100 mil/dia com ROAS 2? Acorda com R$50 mil alocados todo dia (Davi
   Meurer); missão do gestor em uma frase: testar o máximo de variáveis gastando o mínimo nas ruins e o
   máximo nas boas (Kauê Pugliese); habilidades nº 1 do media buyer: isolar variável + identificar padrão
   + bater o próprio controle (Pedro Andrade / Gabriel Saraiva / Dairo Júnior).

Afiliados, e-mail e canais alternativos
 • Modelo afiliado: o segredo é ter milhares de afiliados rodando — "todo dia eu tô escalado" (Guilherme
   Bifi); comissão atrativa > gestor interno; comissão maior = mais campanhas ligadas sem prejuízo (saiu
   de RevShare pra CPA de $120-130+/lead) (Guilherme Bifi); fundo de funil é exclusivo do produtor
   (Guilherme Bifi); top afiliados ganham linha de crédito e lista de compradores pra lookalike (Guilherme

 Bifi); a empresa terceirizou o tráfego: 10 gestores × 10 contas = 100 ativos na mesma oferta (Diogo
 Gomes); mercado gringo é verticalizado (oferta / agência de VSL / afiliados de tráfego) (João Campos);
 afiliado BR roda com estrutura própria e hospeda a VSL — vantagem global (Rafael Pires de Lima /
 João Campos); Paulo pivotou pra base de afiliados usando o tráfego interno só pra validar práticas
 (Paulo Gulluzian); afiliado top escala YouTube enquanto aquece Facebook e testa pre-sale no native em
 paralelo (Paulo Gulluzian).

• E-mail como fonte/teste: validar oferta SEM tráfego pago disparando pra listas alugadas de 2-3 milhões
 (cada disparo ≈ 10k plays; 5-6 envios pra bater controle) (Guilherme Bifi); sequência PaleoHacks: lista
 interna → creative testing de ângulos em e-mail → rede de afiliados de e-mail (40 listas) → só então
 tráfego pago; nos EUA a mídia é cara demais pra testar direto no pago (Ning Li); ângulo de e-mail vira
 criativo de ad e vice-versa (Kyle Dana); lookalike "ultimate" de 2% juntando compradores de Hotmart,
 Kiwi, Eduzz, Ticto e Guru = 3,5 milhões (Luiz Filippe); monetização via Google Ad Manager nos próprios portais com pacote personalizado por histórico de navegação — "tiro de sniper" (Rodrigo Dias);
 modelo Ágora/Empiricus: lead frio → newsletter grátis → front barato → mid → back (Bruno Monteiro).

• Orgânico × pago: botão Impulsionar/turbinar como maior gerador de audiência qualificada (Bruno Tassitani; Leandro Ferrari: nada bate o botãozinho pra seguidor; Leonardo Tabari: 30% mais barato, teto
 R$100-200/dia por conteúdo, limite R$1.000/dia — duplica o post; Iuri Meira gastava R$7-10 mil/DIA
 impulsionando e passava qualquer copy) vs a crítica da Élida Dias ("só faz turbinar quem não sabe o que
 é oferta — boost entrega seguidor de consciência baixíssima; campanha de conversão entrega seguidor
 já condicionado a comprar"); marca viral: creators derrubam o CPA do pago — funil misto R$2M/mês
 (R$1M creators + R$1M tráfego) (Matheus Mota); validação de narrativa no TikTok: 3 vídeos/dia,
 narrativa certa bate 2-4 milhões de views no 3º dia (Matheus Mota); funil orgânico da Gimena: TikTok
 → bio → Instagram → WhatsApp, 3-5 vídeos/dia há 4 anos; impulsiona só os virais direcionando pro
 PERFIL (anúncio no TikTok mata a curiosidade); conteúdo que vira anúncio, não anúncio separado
 (Queila Trizotti); reels validados no orgânico + tráfego em cima = +60 mil seguidores em ~1 mês
 (Hytallo Soares); rodar tráfego da VSL pro perfil oficial acumula seguidores JÁ lucrando (Kips; Élida
 ganha 3.000/dia; Braz Cardoso alerta: seguidores de ad dopaminérgico são desqualificados — produzir
 2x mais conteúdo); SEO YouTube fundo de funil: nome do ARQUIVO do vídeo/thumb com a keyword,
 VidIQ pra achar variações, posição dura anos (Mateus Dias); automação de comentário/DM gera "conversas iniciadas" e turbina o alcance (Thales Laray); ManyChat: fluxo de anúncio→Messenger→broadcast com link de afiliado (Marcelo Távora); anúncio "comente a palavra" com
 6.101 comentários como prova social (Bruno Tassitani); grupos de compra e venda com link encurtado
 no Bitly — destravou trocando a oferta pro contexto do grupo (renda extra) (Junior Iwanowski).

• Funis de call/high ticket: Book a Call (vídeo curto → formulário → closer liga) (João Rocha / Cami
 Figueira); sessão estratégica pra frio vs aplicação direta pra morno/quente vs "saca dinheiro" pra base;
 empilhamento de 8+ funis num produto caro; sessão estratégica saturou no nicho de marketing e segue
 matando em nichos virgens (restaurantes, harmonização) (Cami Figueira); tráfego pro WhatsApp X1 é o
 melhor começo sem caixa (Anderson Freitas / Ton Baralde; João Campos: o anúncio já precisa qualificar); delay no botão: lead mais qualificado × CPL maior — usar quando há poucos SDRs (João Campos); negócio local: nunca mandar direto pro WhatsApp (campanha de mensagens não tem pixel —
 "campanha burra"); pré-sell mínima com page view + evento de agendamento fecha o loop e o pixel
 acha "a mulher certa" sozinho (Gabriel Martins); imobiliária: search Google → página de alta conversão

 com pixel do Meta → remarketing no Meta (arbitragem entre plataformas) (Gabriel Martins); recrutamento é tráfego: vaga local exige canal geolocalizado (Kelly Eleto); tripé de afiliado 2018: story de 15s
 em 3 atos + quiz de 4 sins + página headline-vídeo-botão em delay; sem o CTA "arrasta pra cima"
 explícito os números caíam (Fernando Brasão); isca no anúncio derruba muito o CPC vs venda direta
 (Fernando Brasão); teste seco do Cia: 1 webinário pra 5 dores, 5 páginas iguais mudando headline, 5
 anúncios — o ângulo vencedor escala (André Cia); lançamento pago/inverso: cobrar pela imersão e
 testar o pitch no final (André Cia); funil de lançamento frio do Kayky: anúncio → vídeo longo no
 YouTube → remarketing → página de aula (script do podcast viral regravado trocando o CTA) → WhatsApp; validação de conteúdo com tráfego antes de publicar (melhores momentos + thumbs como ads de
 engajamento) (João Campos/VTurb; teste de thumbnail via campanha de cliques no Meta e A/B nativo
 do YouTube — João/VTurb + Nicholas Fonseca).

Advantage/Andromeda e gestão por IA — arsenal (Ruy Guimarães, #172)
 • Andromeda vs. Advantage: Andromeda é o motor — algoritmo (com hardware desenvolvido com a
  Nvidia) que ranqueia milhares de criativos até o melhor para cada pessoa. Advantage é o tipo de
  campanha — automações de IA de orçamento, público, criativos e entrega no nível do conjunto. "A
  melhor maneira de usar hoje é criar campanhas Advantage com público aberto."
 • Públicos de sugestão no lugar certo: colocar clientes, compradores, participantes de lançamento e
  engajados como público de sugestão no nível do conjunto de anúncios (não na configuração de
  publicidade, que serve só para relatórios). O Facebook entrega primeiro para os públicos de sugestão
  (quentes/mornos) e depois expande automaticamente para público aberto — "o novo lookalike". Ver nas
  colunas de detalhamento para quem está entregando: clientes, engajados ou novos públicos — "o
  suprassumo é aquele criativo estar vendendo para novos públicos" — e o alcance incremental (vender
  para quem normalmente não compraria).
 • Líder vendedor vs. líder ímã vs. clicador: o Advantage elege um líder na campanha. O vendedor é o
  ideal. O ímã gera muito clique e impressão sem initiate checkout; o clicador, idem. Regra: matar o
  ímã/clicador o mais rápido possível (desativar) para o Advantage eleger um novo líder — até encontrar
  o vendedor. "Tem que ter regras pré-estabelecidas de métricas, de quando matar e quando não matar."
 • Régua da morte e régua da vida: skills no Claude com as regras de quando desativar um anúncio/
  campanha (morte) e quando otimizar e escalar (vida). Mais de 70 skills criadas para tráfego pago; a
  análise que demoraria horas é feita em cerca de 5 minutos. O gestor passa 90% do tempo no Claude
  conectado via MCP.
 • CDP próprio há 5 anos: central de dados com todos os pontos de contato (clicou, rolou a página,
  submeteu formulário, viu vídeo, percentualmente). Antes de matar um criativo, ver se ele fez assistência
  de venda para outro vender — "não matar um criativo que está me ajudando a vender". Criado para
  resolver um problema interno (melhorar vendas e automação do time comercial) e depois vendido para
  a Hotmart (C Leads).
 • Distribuição de conteúdo em etapas: tráfego nas etapas de descoberta e relacionamento (conteúdo
  distribuído para topo de funil), público de video view de 95% vira base, depois anúncio de conversão
  para essa base + remarketing em paralelo. "Hoje o que filtra o público é o próprio conteúdo, não é a
  segmentação."
 • Gestor de tráfego como estrategista full-stack: "o gestor de tráfego que só faz tráfego hoje é um
  gestor que vai ganhar pouquíssimo e perder cada vez mais espaço" — tem que avaliar página de vendas,
  VSL, criativo, copy e trazer ideias. "80% do resultado dele não está no gerenciador de anúncios." O
  produtor/expert também tem que entender de tráfego ("não pode ser refém de um gestor") — ele passou
  um prompt ("auditor do gestor de tráfego") para os mentorados colarem no Claude conectado à Meta e
  auditarem o gestor.

Sistema de 3 contas, limite de lance e orçamento total — arsenal (André Xavier, #183)
 • Sistema de 3 contas: (1) conta de limite de lance — validação e preservação de ROAS; (2) conta de
  CBO Advantage — escala controlada; (3) conta de orçamento total — escala anticrise. Cada conta com
  a mesma configuração de publicidade (público engajado = InitiateCheckout; público comprador =
  Purchase). Nunca misturar outra estrutura na conta de limite de lance: "o Meta vai diminuir o
  investimento no limite de lance, porque ele não quer que você controle ele."
 • Validação com limite de lance (bid cap): CBO (1 campanha, 1 conjunto, todos os criativos, mínimo
  15) + ABO (1 criativo por conjunto), ambas com limite de lance = ticket e orçamento de R$ 1.000.
  Rodar 2 dias sem mexer. Ajustar o limite para R$ 10 acima do maior CPA. "Limite de lance não é para
  escalar, é para preservar meu ROAS" — no pior caso a campanha empata (se ganhar todos os leilões
  no ticket, empata; nunca fica R$ 500 negativa num leilão, como sem limite). Se não gastar no limite,
  o criativo é ruim — "sempre que tentei isolar/forçar, tomei prejuízo."
 • Pré-escala com limite de lance: no conjunto que vendeu, subir o orçamento (R$ 1.000 → R$ 50 mil →
  R$ 100 mil) mantendo o limite. Quando bater o teto (ex.: só gasta R$ 30 mil/dia ou R$ 70 mil/dia e
  não passa disso), ir para a escala nas outras contas. Toda sexta subir nova campanha ABO com a leva
  da semana, já no limite validado; contas chegam a 50 campanhas ativas.
 • Escala com CBO Advantage: 1 campanha, 1 conjunto, só os melhores criativos (de preferência 10+
  vencedores, do maior lucro para baixo). Começar com R$ 1.000 e aumentar R$ 500 toda sexta até
  achar o teto (campanhas param em R$ 2 mil, R$ 5 mil, R$ 10 mil). Se o CPA estourar por 2 dias,
  voltar ao degrau anterior; se continuar estourando, ir diminuindo até morrer. Redução de orçamento:
  no mesmo dia em que piorar. Otimização: a cada 2 dias, olhando os últimos 7 dias. Começar com
  orçamento maior (ex.: R$ 5 mil) é possível, mas só com valor cuja perda seja suportável.
 • Escala com orçamento total (lifetime budget): colocar o orçamento de 6 meses (ex.: R$ 1 milhão)
  com o limite de lance validado — o Meta considera o valor total no leilão e você ganha de quem usa
  orçamento diário. Na sexta, encurtar o fim da campanha para 5 a 7 dias (força o gasto no fim de
  semana); na segunda, voltar para 6 meses. Mexer só no período não volta a campanha para
  aprendizado. Se chegar perto do fim do prazo, somar mais orçamento e estender o período em vez de
  desligar. NUNCA sem limite de lance (primeira tentativa dele sem: R$ 50 mil de prejuízo). Para o
  primeiro teste: calcular o gasto diário atual × 6 meses. Usar o limite de lance com que já está
  acostumado; se não gastar ao encurtar, aumentar R$ 5 a R$ 10 no lance no próximo fim de semana.
  Refina o "Hack lifetime budget" já registrado nos benchmarks (Gabriel Medeiros): aqui o prazo é de
  6 meses e o limite de lance é obrigatório.
 • Anti-sobreposição de leilão (2 manobras): (1) domínio novo + link de checkout novo por conta
  (como ser afiliado de si mesmo — o robô do Meta vê um ID novo); mesmo pixel pode ficar. (2) Se os
  custos continuarem altos, alongar o criativo (fundo preto + 1 minuto, reloginho no fim) para virar um
  ID novo. E a regra geral: "onde o criativo nasce é onde ele tem mais resultado" — não duplicar o
  mesmo criativo em várias campanhas.
 • Configuração de publicidade: em cada conta, na aba de configurações de publicidade, cadastrar
  público engajado (quem chega no checkout) e público comprador (Purchase do pixel). O aprendizado
  passa a ser a nível de conta, não de campanha — "tira essa aleatoriedade". Fazer o mesmo em todas as
  contas que abrir. Converge com os públicos de sugestão de Ruy Guimarães (#172), aqui aplicados a
  nível de conta.
 • Primeiro clique vs. último clique: com rastreamento avançado (click ID via GTM/Claude),
  identificar os criativos que dão o primeiro clique para os que vendem no último clique. Regra: escalar
  o do último clique e MANTER o do primeiro ativo no mesmo orçamento — não aumentar o orçamento
  do primeiro (o CPA dele estoura, porque ele não vende no primeiro contato) e nunca desligá-lo.
 • Contingência e rejeição em 2026: período eleitoral estreita TODAS as políticas (não só as
  políticas), por liminar do STF — até anúncio de padaria/crochê cai. Manobras: (1) análise de copy com
  IA para achar o trecho que caiu na política e corrigir; (2) subir em catálogo; (3) BM de backup
  aquecida, já com campanhas em catálogo prontas antes da crise. Farm: criar ativos no celular como
  pessoa; ter uma pessoa só para os ativos. Comprar BM só de fornecedor de confiança, com gastos
  comprovados, e nunca com verificação recente. Detalhe citado: o único dado que o Meta consegue
  cruzar com o Google é o e-mail — BM passada para outro e-mail/domínio é facilmente detectada como
  comercialização de conta.
 • Fontes de atualização: testar sempre; documentação e newsletter do Meta (recebe e-mail a cada
  atualização); Twitter/X — pesquisar "media buyer" e "Meta Ads"; perfis citados: Sapo (DR), Andrei
  Lunevi e Manny Barbas (e-commerce; Manny só roda limite de lance), Alanzord (BR, bid cap).
  Aprendizado: em 2022 aprendeu limite de lance no Twitter; em 2023, a estratégia de mais contas.

Internacionalização por idioma — arsenal (Fellipe Ferini, #176)
 • Lingo 2 em tier 1: a maior arbitragem do DR global, segundo ele, é anunciar em espanhol nos Estados
  Unidos — "uma língua pouco sofisticada, só que você vende para alguém que tem poder aquisitivo".
  Classificação dele: tier é a sofisticação digital do país (tier 1 = EUA; tier 3 = pouco sofisticado; tier 4 =
  nem consegue vender); lingo é a sofisticação da língua (lingo 1 = português e inglês, ultra
  sofisticadas; lingo 2 = espanhol e outras sem um "Érico Rocha" ou "Russell Brunson" formando gente
  em cadeia). "Quer ganhar dinheiro? Anuncia em espanhol nos Estados Unidos." Os gringos só falam
  dos Big Four em inglês (EUA, Canadá, Austrália, Reino Unido) — e nunca de espanhol, francês, alemão,
  italiano ou hindi.
 • Dark countries: país com marketing digital muito fraco (tier 3) e meio de pagamento muito local.
  Sem o meio local, a conversão desaba (ex.: Moçambique: 200 pessoas por dia no checkout e nenhuma
  compra; Nigéria: só 1,9% a 2% têm cartão internacional segundo o Google, mas cerca de 80 milhões
  têm cartão Verve, segundo Ferini). Com plataforma local, o ROAS explode ("já acompanhei pessoas
  que tiveram ROAS de 20 na Angola", com Multicaixa Express); Nigéria tem a Selar; Polônia usa BLIK
  (Ferini considera a Polônia um dark country por isso); Moçambique, M-Pesa. Nesses mercados, VSL
  curta (ex.: 6 minutos) e copy simples bastam — "o público nunca viu aquela oferta" e "o cara vai
  comprar". A complicação é sacar o dinheiro: plataformas locais às vezes só aceitam empresa local e
  vetam brasileiros (a plataforma de Angola "tesourou todos os brasileiros" porque o saque via PayPal
  custava 6% de taxa).
 • Preço em dólar na VSL, moeda local no checkout: "o dólar é a única moeda padrão que tem alcance
  global"; na VSL fala-se em dólar e o checkout converte e cobra na moeda local do comprador, o que
  aumenta a aprovação do cartão.
 • Começar pelo espanhol: língua paralela ao português, 500 milhões de falantes, mercado pouco
  sofisticado e muita gente com cartão de crédito; melhores países: Colômbia, Peru, Paraguai, Uruguai,
  México, Estados Unidos e Espanha (Espanha em euro; os demais em dólar).
 • Ranking de poder aquisitivo por idioma: 1º inglês (de longe), 2º alemão, 3º francês e espanhol
  empatados; em tamanho de público, o espanhol vem depois do inglês.
 • Plataforma por idioma/país: Hotmart/Kiwify com checkout internacional passa cartão; para meios
  locais, usar plataforma local (Selar na Nigéria, Gumroad na Índia com preço em rúpias) ou gambiarra
  via Stripe + offshore (ex.: Stripe aceitando BLIK via site "cart DNA" — citado por Ferini como
  gambiarra, não recomendação).

Taboola/Newsbreak — operação (Anthony Carreiro, #170)
 • Conta gerenciada ("network"): a conta gerenciada tem um gerente por trás e acesso aos publishers
  premium (Yahoo, MSN etc.); "todas são iguais. Não tem network bom, network ruim. Se ela é
  gerenciada, ela vai jogar com os mesmos publishers" — não há aquecimento nem diferença por gasto.
  Dentro dela, criam-se infinitas subcontas (o equivalente ao Business Manager do Facebook). Como
  conseguir: chamar os gerentes de vendas do Taboola (LinkedIn, WhatsApp, e-mail), preencher
  formulário e mandar os funis; ou alugar subconta de agências gringas (5-10% do spend; Aurora
  citada). Self-service vira gerenciada com ~R$ 50-60 mil de gasto.
 • Setup de validação: 1 oferta, 1 presell, 1 campanha em 1 subconta, com 5 imagens + 3 headlines =
  15 anúncios. Setup avançado: 2 campanhas em 2 subcontas. "Tu vai pegar provavelmente uma oferta
  que tá vendendo no Meta, tu vai jogar lá, 90% das vezes dá bom" — a oferta fica isolada como
  variável.
 • Max Conversion com CPA alvo, 100%: nunca rodou bid no Taboola; usa Max Conversion buscando
  CPA, com postback S2S do RedTrack.
 • Otimização de publishers (7h, 8h, 9h): cola a blocklist de ~1.000 publishers ruins antes de rodar; de
  manhã, remove só os publishers ruins que gastaram (não queima exclusão com quem não gastou — há
  limite de exclusões, algo em torno de 1.000-2.000); os publishers bons (MSN, Yahoo, CBS, ABC etc.)
  só são avaliados depois das 16h. "Se gastou em Yahoo, MSN, CBS e não vendeu, é o criativo ou a
  presell" — porque esses sites trazem público qualificado.
 • Desktop vertical, mobile lateral: desktop = menos campanhas com orçamentos grandes (ROAS maior,
  CPA menor, gasta nos publishers certos); mobile = muitas campanhas com orçamentos menores (mais
  inventário, mais publishers ruins). Iniciante começa no desktop. Uma campanha por subconta: "se tu
  sobe a mesma campanha, sobe duas campanhas numa subconta, uma já bate na outra" — uma fica boa
  e a outra para de vender.
 • Regra de decisão oferta vs. presell: "quando a VSL e a presell estavam boas, muitos anúncios
  vendiam. Quando não estava, nenhum anúncio vendia". Duas levas de criativos sem venda → testa uma
  nova presell; de novo sem venda → descarta o funil.
 • "Levantar a peteca e não deixar a peteca cair": duas etapas diferentes — levantar é acertar
  criativos, presell e volume; não deixar cair é otimizar (teste de microlead 1x por semana, teste de
  presell). "Se cai o volume de gasto é como se tu tivesse em cima da montanha e caísse lá para baixo,
  tu tem que subir de novo".

Decisão, contexto e rotina — arsenal (Luan Chendes, #168; Gustavo Lopes, #174; Yago Martins, #180; Guilherme Chagas, #181; Braz Cardoso, #173)
 • Mentalidade ofensiva — ataque vs. defesa (Luan Chendes, #168): analogia do futebol — Tite
  (retranca, 1x0 é goleada) vs. Guardiola (jogar para frente, fazer mais gols do que toma). "Não importa
  quantos gols eu tomo, eu só preciso garantir que eu vou fazer mais gol do que eu tomei". No tráfego:
  "eu não quero só conter prejuízo, eu quero buscar a venda. Se eu vender mais do que eu tô investindo,
  a minha conta vai fechar". O gestor defensivo analisa o que dá ruim; o ofensivo ataca o problema e
  testa. Ele cobra isso do time e prefere "uma pessoa com essa mentalidade do que uma pessoa
  extremamente boa tecnicamente" — já teve no time gente tecnicamente melhor que ele que não gerava
  resultado por não ter a mentalidade.
 • Poucas contas boas + poucas campanhas boas, contra a escala baiana (Luan Chendes, #168): "o jeito
  que eu gosto de trabalhar é encontrar umas contas boas e escalar naquelas contas". Na BH, o que
  escalou foi "algumas contas e o método de ocultar os anúncios", com 20-30 contas — não o volume de
  contas da baiana, que ele chama de "trabalho braçal" e "não considerava um trabalho muito
  inteligente". Campanha de teste 1x1 (1 campanha, 1 conjunto, 1 anúncio; joga todos os anúncios ali,
  escala os bons, mata os ruins) e campanha "gol bolinha" (só anúncios validados, geralmente CBO;
  testou ABO também). Estrutura 1-100-1 (1 campanha, 100 conjuntos, 1 anúncio em cada; orçamento
  de US$ 100-300 por conjunto; volume total de US$ 10-30 mil) — "funciona muito bem,
  principalmente com criativo validado".
 • Descobrir a causa raiz derrubando conta de propósito (Luan Chendes, #168): com queda de contas
  no catálogo, subiu campanha e derrubou umas duas contas de propósito para entender por que caíam;
  achou a causa, testou, e a queda foi de ~50% para 10% das contas. "O cara que realmente é sênior
  vai conseguir: pera aí, isso é um problema que não tem como resolver? Eu testei todas as
  possibilidades, eu esgotei tudo, eu peguei esse problema e fui até os primeiros princípios dele".
 • Google: trocar o anúncio antes da rejeição (Luan Chendes, #168): teoria dos dois robôs — o
  primeiro robô passa e levanta um flag, o segundo analisa e rejeita (mesmo que o anúncio já tenha
  sido removido). Ele identificou o padrão de queda (9h, 15h/16h e meia-noite) e trocava os anúncios 3x
  por dia (até 9h, até 15h, até 19h); as contas passaram a durar mais e no 1º mês faturou múltiplos 7
  dígitos.
 • "Se tem alguém escalando é porque tá dando certo" (Luan Chendes, #168): "tem uns romeno, tem
  uns russos, tem uns chinês, tem uns indianos. Os caras sempre tão escalando. Se tem alguém escalando
  é porque tá dando certo. A gente só precisa descobrir qual é essa forma". Foi assim que descobriu o
  catálogo: o Mateus contou que afiliados russos rodavam assim; ele foi clicando e fuçando no
  gerenciador até achar.
 • Bidcap vs. CPA desejado (Luan Chendes, #168): bidcap (limite de lance) "nunca trouxe escala pra
  gente, nem seis dígitos"; o CPA desejado "funciona melhor pra escala" (menos preciso, mas
  traciona). Bidcap dá estabilidade/previsibilidade (ou vende ou não gasta), mas trava. Ver Divergências.
 • Atacar o gargalo mais barato (Gustavo Lopes, #174): "o que é mais fácil: conseguir 5% de conversão
  numa VSL ou aumentar em 0,5% o seu CTR?" — com CPM fixo, subir CTR derruba o CPC e leva mais
  gente para a VSL. Se o CTR não sobe mais, mexer no ticket médio (mais um upsell) para compensar o
  CPM que subiu. A ordem dele: CPC → connect rate → conversão → ticket médio.
 • "20 segundos de coragem" (Gustavo Lopes, #174): o salto de R$ 20 mil para R$ 100 mil por dia foi
  botar dinheiro no tráfego com o funil estruturado + acertar um criativo — "o mais difícil é começar a
  faturar R$ 15 mil a R$ 20 mil por dia. Depois disso, de R$ 20 mil para R$ 100 mil, é só replicar".
 • Não mexer em nada na primeira semana (Luan Chendes, #168): ao entrar num projeto (ex.: Cariani),
  passou ~10 dias só analisando (campanha, página, criativo, botão, jornada, connect rate) antes de
  subir qualquer coisa; "deixa eu ver se a experiência do lead tá boa. Tá demorando muito para entrar
  no grupo do WhatsApp? [...] só nisso aí tu já perdeu metade do tráfego". Tática: redirect de 5
  segundos para o grupo de WhatsApp se a pessoa não clicar no botão.
 • Pesquisa pós-captação para qualificar lead (Luan Chendes, #168): no lançamento do Pablo, fazia
  pesquisa logo depois que o lead entrava (quanto ganha, empregado/desempregado, filhos, já comprou
  curso online) para saber se o lead era qualificado; "nem sempre o lead mais barato é o melhor lead".
 • Media for equity + founder-led growth como canal inicial (Yago Martins, #180): dar equity aos
  sócios do G4 (Thales, Alfredo, Nardon) em troca de mídia; os 5 fundadores se posicionando como
  criadores geraram confiança antes de a marca existir. Hoje o Instagram do Viver de IA traz mais
  receita que os Instagrams pessoais de Yago e Rafa juntos — a audiência foi transferida para a marca.
 • Automação de contingência/farm de contas (Guilherme Chagas, #181): cita quem automatizou o farm
  de contas no YouTube/Google, mas ressalva que contingência "antes não era tão chata, hoje está" e
  que é o ponto mais manual e difícil de automatizar no tráfego.
 • Orgânico alimenta o pago (Braz Cardoso, #173): o público que chega pelo Instagram vira público de
  envolvimento para o tráfego — mais qualificado, converte melhor na ponta. Por isso os dois canais
  juntos: "por que não os 2? Quando você consegue ter os 2, domina os canais de aquisição".
 • Rodar sem Instagram e com conta nova (Lucas Ramos, #178): ficaram 30 dias rodando sem
  Instagram, com conta do Facebook nova de 10 seguidores — e bateram o ápice de resultado. Audiência
  não é pré-requisito para o funil.
 • Tráfego é a parte mais simples (Lucas Ramos, #178): "considero, desses pilares todos, sem sombra
  de dúvidas, o mais simples e o menos importante"; estrutura 1-3-1 em CBO, público aberto, sem bid
  cap/cost cap. "Quando soltou o Andromeda, foi um auê, o pessoal todo desesperado, mas eu não senti
  diferença de resultado. Até melhorou."
