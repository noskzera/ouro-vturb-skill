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
