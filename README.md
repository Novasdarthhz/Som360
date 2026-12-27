# Som360

App de música em streaming para **Xbox 360 desbloqueado**: catálogo só de
músicas para buscar e tocar, com conta Google comum
(não Premium) por código/QR no celular, sem baixar MP3 manualmente.
Feito para todo mundo usar, em qualquer dash.

> Projeto não oficial, sem ligação com Spotify ou YouTube. O catálogo usa a
> API interna do YouTube Music de forma não oficial; o serviço pode mudar as
> regras e o app pode precisar de atualização.

## O que já funciona

- **Controle pelo celular** (Configurações > Controle pelo
  celular): o Xbox serve um site local e mostra um QR. No
  mesmo Wi-Fi/rede, o celular busca música, toca resultado,
  adiciona à fila, escolhe da fila e controla pausa,
  anterior/próxima, −10/+30, volume da música, repetir e
  aleatório no app aberto. Salve o **atalho na tela inicial**
  (Android e iPhone, sem instalar app): com o plugin, o mesmo
  atalho continua **fora do app, na dash e no jogo**, com a
  fila já preparada e o **volume da música separado do jogo**.
  Sem menu residente e sem LB+RB; no Xbox só a notificação com
  o nome da música, fora do app (nunca dentro dele).

- **Play direto na forma provada primeiro**, sem bootstrap nem
  extras antes; conta Google comum obrigatória validada na
  abertura (cache completo toca sem conta).
- **Início**: Continuar ouvindo e Seus favoritos
  (guardados neste console) e as prateleiras públicas de **mixes e
  playlists** do catálogo. Abrir um mix/playlist mostra as faixas; tocar uma música
  entra na fila da prateleira dela.

- **Explorar**: **Lançamentos**, **Paradas** (álbuns mais ouvidos e top
  artistas), **Momentos e gêneros** navegáveis (rock, brasileira, festa,
  foco e mais), **Novos álbuns e singles** e **Em alta**. Abrir um
  gênero/humor mostra as playlists, álbuns e músicas dele.

- **Navegação por seções**: **LB/RB** nas listas troca entre Início,
  Explorar, Buscar, Perfil e Configurações sem parar a música, com o
  trilho de ícones rotulado à esquerda (Início, Explorar, Buscar,
  Perfil e Armaz. em cima; Config e Desligar embaixo, ícones de
  contorno fino como na prévia aprovada). Na tela "tocando", LB/RB é
  música anterior/próxima.

- **Armazenamento** (trilho **Armaz.**, ou **Y** na tela da conta):
  lista e toca músicas do **pendrive ou HD** do usuário, na mesma
  HUD das listas, **sem internet e sem conta**. Navega dispositivos
  e pastas; **Todas as músicas** procura em todas as pastas do
  dispositivo. Formatos: MP3, M4A/AAC, FLAC, OGG/Vorbis, Opus, WAV,
  WMA e ALAC. Toca direto do arquivo, sem copiar para o cache, com
  título/artista/duração e capa embutida ou da pasta
  (`cover.jpg`/`folder.jpg`) quando existirem; fila é a lista da
  pasta, com pausa, −10/+30, anterior/próxima, repetir/aleatório e
  volume iguais ao streaming.

- Busca completa agrupada com teclado na tela em português (acentos) e
  sugestões enquanto digita: seções de **Músicas, Playlists, Artistas e
  Álbuns** — gênero traz as playlists dele em destaque, banda/cantor traz
  o artista primeiro. Abrir playlist/álbum mostra as faixas e toca na
  fila; abrir artista mostra top músicas, álbuns, playlists e parecidos.
  Fila ("A seguir"), relacionados e letra (sincronizada quando a fonte
  tem; senão letra em texto, avisado na tela), tudo com capas.

- **Perfil organizado em duas colunas** (Editar perfil / Minha
  música), avatar grande, nome em destaque e contagens de
  favoritos/playlists: nome editável, avatar com ícone/cor
  (esquerda/direita nas linhas próprias) ou **foto JPG/PNG do
  HD interno ou do pendrive** (A na linha "Foto do HD ou
  pendrive" abre o seletor com os lugares e o estado de cada
  um, prévia; a cópia redimensionada fica na pasta do app e o
  original não é mexido),
  **favoritos** com coração (LT numa música) e **playlists próprias**
  (criar, renomear, apagar com confirmação, adicionar com RT, tocar tudo
  ou aleatório). Ao abrir uma playlist sua, **Adicionar músicas** busca
  direto para ela e as **sugestões** mostram em alta/variado se ela
  estiver vazia, ou músicas no estilo das presentes; A/RT adiciona uma
  sugestão sem duplicar e o X permite adicionar ou dispensar. Tudo
  guardado na pasta do app, neste console, sem conta, e sobrevive às
  atualizações.

- **Menu de opções da música (X)**: em qualquer lista e nas abas
  A seguir/Relacionados, o X abre as opções da música sem parar a
  reprodução — curtir/descurtir, tocar agora, tocar em seguida,
  adicionar à fila, adicionar a uma playlist, ir para o artista/álbum
  e remover da sua playlist. Voltar à tela "tocando" é no R3
  (apertar o analógico direito); as setas ◀▶ giram as seções,
  igual LB/RB.

- Na tela tocando, **tempo atual e duração total** da música junto
  da barra de progresso, e **letra sincronizada** acompanhando a
  posição real (quando a fonte não tem sincronizada, a tela avisa
  que o destaque é estimado).
- Toca em streaming: começa após poucos segundos de buffer e baixa o resto
  adiantado enquanto toca, até completar e guardar em cache. Música já
  escutada toca do cache, sem baixar de novo. O áudio tem prioridade de
  rede: capa, letra, fila e miniaturas esperam uma folga maior do áudio
  antes de disputar a conexão. Se a conexão cair no meio, o app reconecta
  espaçado na mesma URL e continua do byte exato, sem perder o já baixado
  e sem chamar o resolvedor; recusa de download resolve um stream novo
  espaçado e retoma do byte guardado, sem teto e sem apertar play. Se o
  serviço recusar tudo temporariamente, a sessão é renovada inteira
  (visitor + cookies), a tela mostra a próxima tentativa automática
  (esperas crescentes, sem promessa falsa) e a música começa ou retoma
  sozinha quando ele liberar. A letra sincronizada destaca pela posição
  realmente ouvida, com offset e calibração de deriva.
  A posição exibida é a real (ou 0:00 enquanto não carrega, nunca
  além da duração), capa e letra já baixadas voltam do cache na
  troca de faixa e, esperando a música carregar, a tela diz
  aguardando em vez de indisponível. A reconexão mostra o
  progresso baixado e para com o motivo se não avançar.

- Configurações (botão **Back**): tema escolhível com prévia ao vivo
  (Preto e Cinza é o padrão; também azul, verde, vermelho, roxo,
  laranja e claro), tamanho da interface (Automática/Pequena/
  Normal) e margem da tela com prévia ao vivo na moldura, para
  nenhuma TV cortar as bordas, autoplay e volume
  guardados na pasta do app.

- HUD em português, navegação completa no controle:
  pausar/retomar, voltar 10s, avançar 30s, anterior/próxima (LB/RB na
  tela tocando), abas A seguir/Letra/Relacionados (LT/RT), autoplay,
  repetir, aleatório e volume. No menuzinho da tela tocando as
  **setas andam em 2D entre as fileiras**, sem rodar por todos
  os itens; direita na ponta foca os títulos das abas e
  esquerda na ponta foca o trilho de seções. Com o foco no
  **Volume**, cima/baixo aumenta e diminui em passos de 10
  pontos, com porcentagem e barrinha na hora; para sair, vire
  para o lado. Pular com LB/RB, próxima automática e Tocar em
  seguida **não mudam a tela atual**, só o miniplayer atualiza;
  a tela tocando abre ao tocar numa lista, no Tocar agora ou
  no R3.

- Atualização de dentro do app, com assinatura verificada, backup e
  volta automática para a versão anterior se a nova não abrir.

## Requisitos

- Xbox 360 desbloqueado (ABadAvatar/BadUpdate, RGH ou JTAG).

- Internet no console e **data/hora certas** (relógio errado quebra a
  conexão segura).

- Qualquer dash: Series 360, Aurora, FSD, XeXMenu ou gerenciador de
  arquivos. Não depende de recurso de nenhuma dash específica.

## Instalação

1. Baixe o ZIP de instalação (`Som360-*-instalacao.zip`) da
   [release mais recente](https://github.com/Novasdarthhz/Som360/releases/latest)
   aqui no GitHub. Ele traz a pasta `Som360` pronta, um LEIA-ME em
   português e as artes em preto e cinza (capa, fundo e banner) na
   pasta `artes/`, para usar na sua dash se quiser.

2. Copie a pasta `Som360` inteira para o pendrive ou HD interno
   (por exemplo, dentro da pasta de jogos/apps da sua dash).

3. Abra o `default.xex` pela sua dash. Só isso: sem PC. O plugin de
   segundo plano **não** vem instalado; ele só entra se você
   instalar em Configurações > Segundo plano (plugin), depois do
   aviso e com recuperação provada.

A partir daí o app se atualiza sozinho de dentro dele, sempre pedindo sua
confirmação antes. Cache, configurações, favoritos, playlists, histórico
e logs ficam na pasta do app.

## Compatibilidade (honesto)

Só entra como confirmado o que foi testado de verdade:

- ✅ Series 360 + ABadAvatar (console do autor): abre, busca, toca em
  streaming e usa o cache.

- ❓ Aurora, FSD, XeXMenu, RGH/JTAG e outras placas: o app foi feito para
  funcionar em qualquer dash e desbloqueio, mas ainda **não confirmado**
  em teste real. Relatos ajudam.

- **Largada leve**: a sessão fica guardada na pasta do app, a busca
  agrupada usa poucas chamadas e o play tem prioridade sobre
  miniaturas e extras, para a primeira música entrar rápido sem
  excesso de tentativas no serviço.

## Limitações atuais

- As prateleiras do Início e do Explorar são as públicas do catálogo: o
  que aparece pode variar e não é personalizado pela sua conta.
  Prateleiras de vídeo/podcast ficam fora: só músicas.

- As capas das listas carregam só as que aparecem na tela (com folga
  mínima de rolagem) e ficam em cache na pasta do app.

- A interface é desenhada em 720p e escalada para a TV: o modo
  Automática reserva margem contra o corte das bordas (overscan)
  em qualquer resolução, inclusive 720p/1080p, e em TV de tubo ou
  tela menor (480i/480p, 4:3) encaixa inteira, sem cortar. Se
  ainda cortar, ajuste em Configurações > Margem da tela até a
  moldura inteira aparecer.

- **Plugin de segundo plano (teste, opcional).** O arquivo do plugin
  vem no pacote e baixa assinado pelo atualizador para a pasta do
  app — baixar **não** instala nada. Instalar é só em
  Configurações > Segundo plano (plugin), com aviso antes: slots
  reais do seu `launch.ini`, só slot livre sem tocar nos seus
  plugins, backup com nome novo e o pior caso dito (se travar, a
  dash pode não abrir no próximo boot). Sem recuperação executável
  fora do Xbox, o instalador recusa e não altera nada. Desinstalar
  pelo app apaga só a nossa linha. Ainda não provado em console
  real; quem testar, conte o resultado. Nunca instale plugin sem
  ter como desfazer.

## Conta Google

Conta Google comum (não Premium) obrigatória, por código/QR no
celular; a senha nunca passa pelo app e o acesso fica em
`conta.txt` na pasta do app. Música já completa no cache toca
sem conta pelo X na tela da conta.

## Licenças e créditos

Código próprio, feito do zero. Bibliotecas usadas:

- xsdk (MIT) — toolchain e base do console.

- mbedTLS 3.6.2 (Apache-2.0) — conexão segura.

- FFmpeg-xenon / FFmpeg 9.1 (LGPL 2.1 ou posterior) — decodificação AAC e
  JPEG; textos de licença e oferta de fonte/relink acompanham o pacote.

- Fonte DejaVu Sans/Bold (licença DejaVu, texto no pacote).

- Pacote de CAs da Mozilla via curl.se (MPL-2.0).

- Letra sincronizada via LRCLIB quando disponível, com crédito na tela.

## Novidades 0.4.44

O ciclo seguinte acontece na hora prometida no painel e retoma
do mesmo ponto sozinho, sem apertar play; o painel mostra
quantos cliente+formato já foram tentados e em que ciclo.
Entram o cliente do próprio catálogo de música com conta
(WEB_REMIX) e as versões atuais dos clientes de música
(Android Music 9.51.51 e iOS Music 9.51), com log cliente a
cliente sem truncar. Regras assinadas v11.

## Novidades 0.4.44

Ataque final ao teto de 1 MiB: escopo da conta ampliado (relogar uma vez), tv_samsung/tv7/embedded/mweb/web com conta, formatos progressivos sondados alem do limite e, se nenhum caminho entregar alem do teto apos 3 ciclos inteiros, tela honesta sem loop infinito mantendo posicao e parcial. Sem promessa de imunidade.

## Novidades 0.4.47

Caminho grande SABR/UMP: protocolo atual dos clientes nos isentos visionos e ios_producer (inclusive variantes com conta), provado fora do console com Hail to the King inteira sem PO token em 2026-12-24. Segmentos montam o mesmo arquivo do cache, retomando do byte guardado; regras assinadas v13. Ainda nao confirmado no console; sem promessa de imunidade.

## Novidades 0.4.49

Barra real com baixado %, troca SABR em segundo plano sem pausar download/som, fila enxuta apos formas SABR, motivo de cada forma recusada no painel/log, proxima pre-resolvida: pular inicia direto sem Reconectando quando nao e erro. Regras v16. Ainda nao confirmado no console; sem promessa de imunidade.

Novidades 0.4.49: forma SABR cookie-sem-visitor (modo 3), provada fora do console em 2026-12-24, nas formas anonimas e com conta; diagnostico de cookies corrigido.

## Novidades 0.4.52

Ataque ao teto de 21% (1 MiB): SABR tambem nos clientes com
conta (android/iOS/vr/musica) e sessao renovada na troca em
segundo plano, para nao ficar preso na sessao marcada guardada;
painel diz sabr entrou X de Y formas com motivo das recusadas.
Capinhas nas cores dos 7 temas: Configuracoes > Tema > X aplica
capa/fundo/banner do tema olhado na dash (pasta do app e
importacao da dash reconhecida, backup .bak-som360, nada
apagado). ZIP Som360-Capinhas-Todas-as-Cores.zip com as 21
artes para compartilhar. Regras v16. Ainda nao confirmado no
console; sem promessa de imunidade.


Novidades 0.4.52: fila enxuta de 5 formas SABR provadas (a rajada de 41 clientes mantinha a marcacao do servico viva e tudo recusava), painel com motivos agregados no comeco sem truncar, conta invalida pede relogin pelo codigo/QR sem rajada anonima, e capinha do tema grava e confere cover/capa/background/fundo/banner na pasta do app e na importacao da dash achada nos dispositivos (Hdd1/Usb), dizendo na tela onde gravou; feche e reabra a dash para reler a capa. Regras v17.

- 0.4.52 (2026-12-24): regras v18 aplicadas de verdade (parser lia a versao texto do primeiro cliente; painel regras v0), fila enxuta embutida sem regras baixadas, e POST repete uma vez em conexao nova apos roteador/Wi-Fi reiniciado (http/transp nas formas SABR).

## Novidades 0.4.55

sabr 0/0 corrigido: chamada na espera entre ciclos nao apaga as formas SABR tentadas nem conta como ciclo; painel mostra as formas tentadas de verdade. Regras v19.

## Novidades 0.4.55 (forma provada)

Foto sabr 0/17 http=10: a fila tentava formas nunca provadas
(visionos sem cookie, ios_producer sem visitor e sem cookie) e
formas com conta que tomam HTTP 400. A prova que drena SABR
inteiro usa sessao com cookies sempre: visionos visitor+cookies
e ios_producer cookie-sem-visitor entram primeiro, sessao fresca
uma vez por processo em vez da guardada marcada, WEB_REMIX com
key do bootstrap, bootstrap so com UA, sem Accept duplicado e
segmentos SABR sem cabecalhos X-YouTube, igual a prova. Regras
v21. Ainda nao confirmado no console do David; sem promessa de
imunidade.

## Novidades 0.4.56

Fator achado variando um por vez: rajada/historico, nao a forma do pedido. So visionos + ios_producer-cookie SABR, espacadas 2 s, sessao fresca por processo, cookie mesclado como jar, sem Bearer no SABR e sem repetir POST em HTTP 400/403. Provado fora do console: Hail to the King inteira, 4.953.649 bytes, 305,9/305,9 s. Regras v22.

## Novidades 0.4.57

Botao de desligar no pe do trilho funcional: seta esquerda ate o trilho, desce ate Desligar e A abre o menu com Reiniciar o app (fecha e abre o Som360 pelo launcher) e Desligar (volta pra dash); B cancela. Correcao de reproducao da 0.4.56 mantida. Regras v22.

## Novidades 0.4.59

Correcao da recusa de login nas formas com cookie: as formas
SABR sem cookie (visionos visitor-sem-cookie e ios_producer
sem visitor/sem cookie, provadas drenando musica inteira fora
do console) entram primeiro, depois as com cookie, espacadas
2 s. Sessao do player separada da do catalogo e nova apos
ciclo com LOGIN_REQUIRED; a conta so e chamada depois das
formas anonimas. Regras v23. Ainda nao confirmado no console
do David; servico nao oficial, sem promessa de imunidade.

## Novidades 0.4.60

Devolvido o que a 0.4.59 removeu (mesmo enxuto nao passou no console do David): conta Google comum obrigatoria como estava e validada na abertura, extras capa/letra ja na troca e fila/relacionados apos buffer seguro, pre-resolver a proxima faixa e formas com cookie/conta pelo SABR/reserva direta depois das anonimas. A primeira chamada continua a forma pura sem visitor/sem cookie. Regras v25. Ainda nao confirmado no console do David; servico nao oficial, sem promessa de imunidade.

## Novidades 0.4.62

Auditoria do caminho autenticado: o Bearer do device code só
vale na família TV, a forma `tv-conta` 5.x não entrega
`serverAbrStreamingUrl` (só a reserva direta com teto de
1 MiB) e as formas com conta não-TV tomavam HTTP 400 gastando
a fila antes dela. Agora `tv7-conta` (TVHTML5 7.x) é a
primeira autenticada, as inválidas saíram da fila e o backoff
do SABR é respeitado. Se nem os isentos anônimos nem a TV com
conta passarem do teto nesta conexão, entra como **última
reserva** o proxy local (`local=true`) de instância pública
compatível com Invidious Companion: busca pelo IP da
instância, sem conta/cookie/visitor, aceito só com sonda além
de 1 MiB; a lista vai nas regras assinadas v27 e pode ser
trocada/desligada sem nova versão. Provado fora do console em
2026-12-25 drenando uma música inteira (3.856.360 de
3.856.360 bytes em Range). Instância pública pode falhar ou
limitar; sem promessa de imunidade. Quem toca limpo nunca
chama o proxy.

Sonda de teto em 2 MiB (1 MiB dava falso sem-teto).

## Novidades 0.4.63

- "Reconectando..." simples, sem códigos na tela; diagnóstico
  completo só no log ao lado do app.
- Configurações > Segundo plano (plugin) em modo inerte: mostra os
  slots reais do `launch.ini` de quem usar e recusa instalar,
  porque o arquivo do plugin não vem nesta versão. Nada é alterado
  no `launch.ini`. O plugin enxuto (log + fila + menu L3+R3, sem
  áudio ainda) já compila e valida fora do console; ativação só
  com recuperação executável provada.
- Regras v27. Quem já tem atualiza por dentro do app.

## Novidades 0.4.66

- **Plugin de segundo plano disponível para testadores**, com aviso
  antes de instalar: arquivo no pacote e download assinado pelo
  atualizador (baixar não instala), instalador com slots reais,
  só slot livre, backup distinto, pior caso dito e recusa sem
  recuperação executável fora do Xbox. Desinstalar pelo app.
  Menu L3+R3, áudio da fila pré-decodificada, pop-up menor
  configurável (ficar/sumir e canto). Ainda não provado em
  console real.
- Regras v27. Quem já tem atualiza por dentro do app; o arquivo do
  plugin baixa na procura de atualização.

## Novidades 0.4.67

- **Reserva antecipada para quem está marcado**: depois de 3
  formas falhadas sem nada para tocar, o proxy local tenta cedo
  em vez de esperar a fila inteira de recusas em 0%; se não
  entrar, a fila continua e a sonda não repete no mesmo ciclo.
- Tela de entrada negada explica o "acesso bloqueado" do Google
  no celular: tentar outra conta Google comum (não de escola,
  trabalho ou supervisionada); sem conta, X ouve cache completo
  e Armazenamento.
- Regras v27. Quem já tem atualiza por dentro do app.

Novidades 0.4.68: reserva mais firme para quem continua em 0% (servidor europeu primeiro, sondas repetidas e nova tentativa no fim da fila). Regras v28.


## Novidades 0.4.71

- Todas as cores na galeria Trocar capa da dash: ao abrir, o
  app deixa `capa-<tema>.png` e `fundo-<tema>.jpg` dos 7 temas
  na própria pasta. Saiu a opção de aplicar capa no app
  (Configurações > Tema > X) e a gravação na importação da dash;
  a escolha fica só na dash. Cópias genéricas/duplicadas nossas
  saem da galeria com backup `.bak-som360`.
- Regras v28. Quem já tem atualiza por dentro do app.

## Novidades 0.4.72

- Cópia do plugin corrigida: instalador usa os nomes de drive
  do xsdk (`usb0:`, `hdd:`) e, se a pasta `plugin\` recusar a
  cópia, usa a raiz do mesmo dispositivo com a linha
  acompanhando. Aviso, slot livre, backup e recusa sem
  recuperação executável continuam iguais.
- Regras v28. Quem já tem atualiza por dentro do app.

## Novidades 0.4.73

- Instalador do plugin com reservas para o erro 5 ao copiar
  para o pendrive do desbloqueio (ABadAvatar, `launch.ini` na
  raiz do pendrive FAT32): tenta `plugin\` e a raiz do
  pendrive, depois `hdd:\plugin\` no HD interno e, por
  último, a própria pasta do app sem cópia; a linha escrita
  acompanha o destino que funcionou e o erro mostra cada
  tentativa com o código. Backup ao lado do `launch.ini` ou
  na pasta do app; edição por temporário ou sobrescrevendo o
  arquivo existente, sempre conferida.
- Aviso com pior caso, só slot livre e recusa sem recuperação
  executável continuam iguais. Plugin ainda não provado em
  console real.
- Regras v28. Quem já tem atualiza por dentro do app.

## Novidades 0.4.74

- **Música local no segundo plano corrigida** (relato de
  testador: plugin instalado, música do HD tocando no app e
  parando ao voltar para a dash): a fila do Armazenamento agora
  entra na fila do plugin e a faixa atual e a próxima são
  pré-decodificadas do arquivo local (MP3, FLAC, OGG, WAV, WMA,
  M4A e afins, qualquer taxa de amostragem, reamostrado para
  48 kHz), igual ao streaming. Comandos do menu L3+R3
  (pausar, próxima, anterior, volume) valem também no local.
  Deixe a música tocar um pouco dentro do app antes de sair,
  para dar tempo de preparar a atual e a próxima.
- Nada muda nas regras de segurança do plugin: aviso com pior
  caso, só slot livre, backup conferido, recusa sem recuperação
  executável fora do Xbox, desinstalar pelo app. Não remova
  outros plugins por causa disto.
- Regras v28. Quem já tem atualiza por dentro do app.

## Novidades 0.4.75

- Instalador do plugin: arquivo diferente num destino não trava
  mais a instalação (é pulado, sem sobrescrever; as reservas
  seguintes tentam) e cópia parcial nossa é completada. Quem já
  tem o plugin instalado atualiza o arquivo em Configurações >
  Segundo plano (plugin), com o antigo guardado e sem editar o
  `launch.ini`.
- Plugin v7: o marcador de boot não mata mais o plugin para
  sempre (pula um boot só), a fila é assumida depois de sair do
  app, janela de 4 músicas pré-decodificadas, streaming só com
  cache completo e logs de diagnóstico no app e no plugin.
- Teste: atualizar pelo app; quem já tinha o plugin, atualizar o
  arquivo na tela do plugin e reiniciar (duas vezes se nada
  tocava); tocar 1 minuto no app, voltar pra dash, esperar 15 s.

## Novidades 0.4.79

- **Pulando pelo menu só repetia ~3 músicas** (relato do autor
  na 0.4.78/plugin v10: na dash, L3+R3 + R3 próxima/L3 anterior
  só alternava entre as mesmas ~3). Causa: o app só
  pré-decodificava atual+3 para o segundo plano e o plugin,
  caindo em faixa sem preparo, embrulhava para a próxima
  preparada — ciclo das mesmas poucas. Correção: o app
  prepara atual + 16 próximas + 3 anteriores, com orçamento
  de bytes estimado dos `.s360a` (144 MiB, dentro do cache de
  200 MB; na prática ~12–16 músicas típicas), só de cache
  completo ou arquivo local, sem rede/conta; o resumo da fila
  cobre quais faixas estão preparadas e o log do app mostra
  "preparadas X/Y". Plugin v11: L3 caindo em faixa sem preparo
  anda para trás até a anterior preparada, em vez de pular
  para frente de volta para a que tocava.
- Quem já tem o plugin: atualize pelo app, depois
  Configurações > Segundo plano (plugin) > **Atualizar o
  arquivo do plugin**, **reinicie uma vez**, toque uma música,
  deixe o app preparar um pouco, saia pra dash e pule várias
  com **L3+R3 + R3** — não pode repetir as mesmas 3. Só toca
  em segundo plano música já baixada por completo ou do
  Armazenamento.

## Novidades 0.4.78

- **Plugin v10: menu que funcionava mas não aparecia** (relato do
  autor na 0.4.77/plugin v9: L3+R3 abre, R3 próxima e L3
  anterior funcionam, música toca, mas nada aparece na tela).
  O plugin roda em thread de sistema e o sistema suprime o
  aviso (XNotify) vindo dela. O plugin v10 libera o aviso com
  trava de segurança: só no kernel exato esperado
  (2.0.17559.0) e só se a instrução no endereço for a prevista
  (branch condicional curto vira incondicional para o mesmo
  alvo); já liberado por outro plugin, não escreve de novo;
  qualquer outra coisa, recusa sem tocar em nada e registra a
  palavra no `Som360Plugin.log`. Recusar não quebra áudio nem
  comandos, só o aviso segue invisível.
- Quem já tem o plugin: atualize pelo app, depois
  Configurações > Segundo plano (plugin) > **Atualizar o
  arquivo do plugin**, reinicie uma vez, toque uma música, saia
  pra dash e aperte **L3+R3** — o menu tem que aparecer. Se
  não aparecer, mande o `Som360Plugin.log` da raiz do
  pendrive/HD.

## Novidades 0.4.77

- **Atalho do menu do plugin: L3+R3** (aperte os dois analógicos
  juntos), no lugar do Back+LB. Na Series360 o Back abre o menu
  da dash e LB/RB trocam de aba, então o atalho antigo sempre
  colidia com a dash. Dentro do menu: A pausa, R3 próxima, L3
  anterior, cima/baixo volume, B fecha — sem LB/RB.
- **A música continua de onde estava** ao voltar pra dash/jogo:
  o app grava a posição na fila e o plugin retoma dali, em vez
  de recomeçar do início da faixa.
- Quem já tem o plugin: atualize pelo app, depois
  Configurações > Segundo plano (plugin) > **Atualizar o
  arquivo do plugin**, reinicie uma vez, toque uma música, saia
  pra dash no meio dela e aperte **L3+R3**.

## Novidades 0.4.76

- **Plugin v8: menu Back+LB que não abria** (relato do autor:
  música tocando em segundo plano, nenhum menu/aviso ao apertar
  Back+LB). O plugin resolvia controle e aviso na tela uma vez
  só, logo no boot; se falhasse naquele instante, menu e aviso
  ficavam mortos até reiniciar, mesmo com o áudio tocando. Agora
  ele tenta de novo a cada 5 s até conseguir, lê o controle com
  `XINPUT_FLAG_GAMEPAD` e reserva, mostra um aviso só ao abrir o
  menu e grava no `Som360Plugin.log` o resultado da leitura do
  controle por usuário e os botões vistos — se ainda não abrir,
  o log diz onde parou. Sem hook/patch novo.
- **Próxima que não entrava** (tocou só a escolhida): faixa sem
  preparo na fila fazia o plugin avançar e ficar em silêncio
  para sempre. Agora ele pula para a próxima preparada (volta
  sem repetir a que acabou), abre a seguinte na hora, destrava
  o fim da faixa se o áudio não drenar e loga fim/próxima/
  caminho. Sem nenhuma outra preparada, para e diz no log.
- Para testar as duas coisas: atualizar pelo app; quem já tem o
  plugin, Configurações > Segundo plano (plugin) > Atualizar o
  arquivo do plugin, reiniciar uma vez, tocar uma música, sair
  pra dash, apertar Back+LB e deixar a música acabar pra
  próxima entrar sozinha. Se algo falhar, mandar o
  `Som360Plugin.log`.
- Regras v28. Quem já tem atualiza por dentro do app.

## Novidades 0.4.80

- Plugin v12: L3+R3 abre o menu como diálogo nativo do sistema
  (Pausar/Retomar, Próxima, Anterior, Volume +/-, Fechar), sem
  toast síncrono ao abrir — corrige o menu invisível e o
  travamento relatados na 0.4.79.

## Novidades 0.4.81

- **Regras v29**: a instância reserva `inv.nadeko.net` morreu
  (HTTP 500) e saiu da lista; entram `yt.basedfemboy.de` e
  `invi.susurrando.com`, provadas fora do console com HTTP 206
  além de 2 MiB, atrás dos dois servidores que já funcionavam.
  É a correção para música que não carrega / fica em
  "Reconectando". Se continuar, mande o `som360.log` da mesma
  pasta do app (não o `default.log`).
- **Plugin v13**: na 0.4.80 o menu L3+R3 continuou sem aparecer
  (só avisos) e o L3 de voltar congelou a tela. O diálogo agora
  usa overlapped com evento (como a referência do xsdk), tenta
  de novo por alguns segundos quando a UI do sistema está
  aberta (retorno 5) em vez de desistir no aviso, reabre 800 ms
  depois de cada comando e abandona em 60 s voltando aos botões
  físicos. Quem já tem o plugin atualiza o arquivo em
  Configurações > Segundo plano (plugin) e reinicia uma vez.
  Se não aparecer, mande o `Som360Plugin.log` da raiz do
  pendrive/HD.
- Quem já tem atualiza por dentro do app; ZIP de instalação é
  para a primeira vez e já traz o plugin na pasta. Nada é
  ativado em console nenhum por nós; `launch.ini` intocado.

## Novidades 0.4.82 — atalho novo: LB+RB

- **O menu do plugin agora abre com LB+RB** (os dois ombros
  juntos), não mais L3+R3: na Series360 o R3 esconde os jogos
  e atrapalhava. Dentro do menu, **seta direita = próxima,
  seta esquerda = anterior**, A pausa, cima/baixo volume,
  B fecha.
- **Dentro do Som360 (Configurações inclusive) o LB+RB também
  abre**, com aviso na tela enquanto o diálogo abre; antes não
  acontecia nada visível ali. O app também passou a gravar o
  heartbeat mesmo sem música na fila, para o plugin saber que
  ele está aberto.
- Plugin v14, regras v29 (as mesmas da 0.4.81, publicada
  minutos antes; esta substitui). Quem já tem o plugin
  atualiza o arquivo em Configurações > Segundo plano (plugin)
  e reinicia uma vez. Nada ativado em console nenhum por nós;
  `launch.ini` intocado.

## Novidades 0.4.84 — hotfix app + plugin v16 (sem menu desenhado ainda)

- **Home não alterna mais**: o Home 2x da 0.4.83 brigava com o
  overlay do sistema; **LB+RB juntos** é o único atalho do
  menu (aviso na tela + botões físicos: A pausa, seta direita
  próxima, esquerda anterior, cima/baixo volume, B fecha).
  Home só marca `guide_visto`, suprime os botões e fecha o
  menu em silêncio. Com a UI do sistema ativa
  (`XamIsUIActive`, se resolver), sem XNotify nem comando e
  bordas resetadas.
- **Avisos**: fila com coalesce e defer (≥750 ms de UI
  inativa e ≥1 s entre avisos), log antes/depois com retorno
  e elapsed ms.
- **Áudio**: troca de título só agenda; re-registra só com
  callback parado ≥2 s, backoff 2/4/8 s, teto de 5 por
  episódio (watchdog não infinito); sem driver, só com faixa
  tocável, app fechado e não pausado.
- **App**: posição fora do resumo da fila (heartbeat de 3 s,
  log só em mudança real; linha `posicao` continua no
  arquivo), `pronta[]` uma vez, validação do `.s360a`
  memoizada por id/mtime/tamanho, `pre_pedir` sem recriar
  thread para a mesma janela em <10 s (recheck da atual a
  partir de 2 s) e pré-decodificação com duty-cycle (atual/
  próxima sem pausa, demais pausa com teto de 2 s).
- **Plugin**: fila rasgada não derruba a pasta achada, busca
  de pastas round-robin com backoff, log/flag do input
  corrigidos e sonda VdSwap somente leitura (kernel + 4
  palavras em `0x800C8B90`, uma vez, sem patch) para o menu
  desenhado de uma próxima etapa.
- Plugin v16, regras v29. Quem já tem o plugin atualiza o
  arquivo em Configurações > Segundo plano (plugin) e
  reinicia uma vez; depois toque, saia pra dash (a música
  continua) e aperte LB+RB. Se algo falhar, mande o
  `Som360Plugin.log` da raiz do pendrive/HD. Nada ativado em
  console nenhum por nós; `launch.ini` intocado.

## Novidades 0.4.85 — plugin v17 (passo único, sem menu desenhado ainda)

- **Áudio na dash**: frames em rotação 4 → 16 (com 4, a
  rotação de ~21 ms igualava o atraso do sistema e o callback
  podia sobrescrever frame ainda na fila do driver) e anel
  pré-enchido (~0,68 s) antes de tocar.
- **Menu sem mexer na dash**: sem hook no XInput não dá para
  suprimir a entrada da dash (captura total = painel
  desenhado/hook, etapa futura), então os comandos saíram de
  A/B/setas: **LB+RB** abre/fecha, **L3** pausa/retoma (ao
  soltar), **LT** anterior, **RT** próxima, **segurar
  L3+LT/RT** volume. A/B/setas/X/Y/Start/Back/R3 não geram
  comando com o menu aberto. No jogo, LT/RT/L3 chegam ao jogo
  também.
- **Aviso curto**: título truncado e controles abreviados.
  Centralizar de verdade é o painel desenhado; o aviso do
  sistema (XNotify) tem posição própria.
- **Reassumir/largada**: janela de app aberto 8 → 6 s,
  episódio de re-registro em +1 s com backoff 2/4/8 (só com
  callback parado ≥2 s), episódio esgotado limpo ao reassumir
  e em comando de tocar, log do tempo até assumir/tocar e
  log decisivo de sem-áudio a cada 10 s.
- Plugin v17, regras v29. Quem já tem o plugin atualiza o
  arquivo em Configurações > Segundo plano (plugin) e
  reinicia uma vez. Nada ativado em console nenhum por nós;
  `launch.ini` intocado. Só o console confirma.

## Novidades 0.4.86 — plugin v18 (sonda decisiva E1, sem hook novo)

- **Passo calmo**: captura de botões (só vão ao jogo com o
  menu fechado) e menu desenhado estão em preparação. Antes
  de qualquer patch, o plugin v18 faz sondas
  **somente-leitura**, uma vez cada, com log decisivo no
  `Som360Plugin.log`: `sonda-vdswap` compara as 4 palavras em
  `0x800C8B90` com as esperadas do XenonFPS (MIT, kernel
  2.0.17559.0; testado por ele no BadUpdate, ABadAvatar não
  provado) e loga o veredito; `sonda-xinput` resolve o
  `XamInputGetState` (ordinal `0x191` + vizinhos), loga as 8
  palavras da entrada, a classificação (detour de outro
  plugin? branch nas 4 primeiras?), amostra do usuário 0 e
  calibração do timebase, repetindo uma vez após troca de
  título para provar estabilidade.
- Decisão do hook VdSwap com trampolim especial de 11
  palavras (a palavra 1 é um `bl` relativo) e captura pura
  (zeragem preservando retorno/packet, drenagem, deadline
  fail-open, dono) estão host-testadas, **não ligadas** ao
  caminho quente. Atribuição MIT do XenonFPS no fonte.
- Menu/botões iguais aos da 0.4.85 (LB+RB, L3/LT/RT). Nada
  patchado nesta versão; patch XNotify existente fica.
- Plugin v18, regras v29. Quem já tem o plugin atualiza o
  arquivo em Configurações > Segundo plano (plugin),
  reinicia uma vez, toca, sai pra dash, entra num jogo (ou
  volta) uma vez e manda o `Som360Plugin.log`. Nada ativado
  em console nenhum por nós; `launch.ini` intocado.

## Novidades 0.4.87 — plugin v19 (sonda na pasta do app)

- Na 0.4.86 o log da sonda não foi achado: as linhas
  `sonda-vdswap`/`sonda-xinput` só iam para o
  `Som360Plugin.log` da **raiz** do primeiro dispositivo
  gravável, enquanto o `som360-plugin-estado.txt` na pasta do
  app provou o plugin vivo (heartbeat 327). Correção sem
  hook/patch novo: as mesmas linhas ficam guardadas em
  memória e são gravadas também em
  **`som360-plugin-sonda.txt` na pasta do app**, ao lado da
  fila/estado, quando a pasta é achada e de novo após a
  segunda sonda. O cabeçalho traz versão do plugin, caminho
  do log da raiz escolhido (ou a falha/status de cada
  candidato), pasta do app e estado/heartbeat.
- `iniciar_log` não assume mais sucesso do
  `xsdk_plugin_log_open` (void, só guarda o ponteiro; o append
  falhava em silêncio): escreve a primeira linha e relê o
  arquivo, tenta o próximo candidato se não gravou, e se
  nenhum gravar a sonda na pasta ainda sai explicando.
- Menu/botões iguais aos da 0.4.86 (LB+RB, L3/LT/RT). Nada
  patchado nesta versão; patch XNotify existente fica.
- Plugin v19, regras v29. Quem já tem o plugin atualiza o
  arquivo em Configurações > Segundo plano (plugin),
  reinicia uma vez, toca, sai pra dash, entra num jogo (ou
  volta) uma vez e manda o `som360-plugin-sonda.txt` da pasta
  do app. Nada ativado em console nenhum por nós;
  `launch.ini` intocado.

## Novidades 0.4.88 — plugin v20 (marcador não mata em silêncio)

- Relato na 0.4.87: depois de atualizar e reiniciar, sem
  música na dash, sem menu LB+RB, sem notificação e sem
  `som360-plugin-sonda.txt` na pasta do app. Causa provável
  no código (não provada em hardware): o marcador de boot
  era criado a cada boot e apagado só após 120 s vivo;
  reiniciar rápido para testar a atualização deixava o
  marcador e o boot seguinte retornava cedo em silêncio
  total — os 4 sintomas juntos.
- Boot curto normal e boot travado não dá para distinguir
  com segurança pelo que o plugin enxerga (a thread roda com
  a dash travada; o relógio não prova travamento), então a
  decisão registrada no código (`marcador_boot.h`): **um
  boot curto sozinho nunca pula o seguinte**. Só 2 curtos
  seguidos pulam um boot, e esse pulo não é silencioso:
  patch XNotify existente + resolver xam + aviso na tela
  para reiniciar uma vez + sonda na pasta do app explicando
  (achada somente-leitura pela fila/estado existentes, sem
  criar arquivo em pasta errada). O pulo consome o marcador;
  o boot seguinte volta sozinho. Recuperação de verdade
  continua sendo o pendrive de resgate.
- Vida do marcador: 120 s → **45 s vivo** no loop (com os
  20 s de sono inicial, ~65 s desde a carga: tempo de a dash
  subir e o boas-vindas aparecer), ou menos: apaga assim que
  o boot prova saúde (troca de título ou heartbeat do app).
  Marcador antigo vazio (formato v19) vale graça.
- Sonda mesmo sem fila válida: fila que existe mas não
  valida (-1) numa pasta candidata grava o
  `som360-plugin-sonda.txt` ali uma vez dizendo isso (antes
  a pasta só era achada com fila válida e a sonda nunca
  saía); cabeçalho ganhou `boot_pulado`, `marcador_curtos`
  e `fila`.
- Menu/botões iguais aos da 0.4.85 (LB+RB, L3/LT/RT). Sem
  hook novo, sem menu desenhado/captura nesta versão; patch
  XNotify existente fica.
- Plugin v20, regras v29. Quem já tem o plugin atualiza o
  arquivo em Configurações > Segundo plano (plugin),
  reinicia uma vez, espera a dash, toca, sai pra dash e
  aperta LB+RB; se falhar, manda o
  `som360-plugin-sonda.txt` da pasta do app (agora tem que
  existir) e o `Som360Plugin.log` da raiz se houver. Nada
  ativado em console nenhum por nós; `launch.ini` intocado.

## Novidades 0.4.89 — plugin v21 (sonda na tela)

- **Veredito da sonda na tela**: Configurações > Segundo
  plano (plugin) mostra o resumo da sonda da própria pasta
  (A detalha desenho/controle/destino/estabilidade), sem
  caçar arquivo. A sonda real provou VdSwap e
  XamInputGetState já em detour para `0x91D6xxxx` (provável
  GodStix): menu desenhado/captura não ligam por cima sem
  encadear hook alheio, então o menu fica na notificação,
  com segurança. Sem hook novo.
- **Ponteiro de pasta**: o app grava
  `Som360Plugin-pasta.txt` na raiz dos dispositivos que
  alcança; o plugin lê no máximo 5 raízes fixas, valida e
  usa essa pasta com prioridade só se houver fila nossa lá.
  Sem varredura de diretório; cópia em pasta de instalação
  extraída não se perde de outra cópia.
- **Diagnóstico de carregamento** em Configurações: última
  forma/reserva, resultado, teto e tentativas, para foto.
  Arquivo certo: `som360.log` da pasta, não `default.log`.
- Plugin v21, regras v29. Quem já tem o plugin atualiza o
  arquivo dele na mesma tela e reinicia uma vez.

## Novidades 0.4.90 — plugin v22 (menu desenhado encadeado)

- Menu desenhado + captura encadeados com o detour exato
  ja presente (provavel GodStix): so kernel 2.0.17559.0 e
  destinos exatos da sonda, anterior chamado primeiro uma
  vez, divergencia recusa sem escrever nada e fica na
  notificacao. LB+RB abre/fecha; aberto, A/B/setas/LT/RT/
  volume sao do menu e nao mexem na dash/jogo; fechado,
  botoes vao ao jogo. Pop-up desenhado no canto quando o
  caminho encadeado esta ativo; XNotify de reserva.
- Loop Reconectando a 0,00% (caso dege) corrigido: link
  final longo da reserva proxy nao e mais cortado em
  silencio, falha sem progresso gira de servidor e tem
  teto honesto; diagnostico mostra o ultimo erro.
- Plugin v22, regras v29. Quem ja tem o plugin atualiza o
  arquivo dele em Configuracoes > Segundo plano e
  reinicia uma vez. Ainda nao provado em console real.

## Novidades 0.4.91 — plugin v23 (rollback de segurança)

- Testador relatou na 0.4.90/v22 só a mensagem, sem menu
  desenhado, e o plugin crashando o Xbox. Sem log/sonda
  dele, a causa não está provada.
- Menu desenhado/captura encadeados da v22 **desligados**:
  nenhum hook novo é instalado. Menu volta à notificação
  (LB+RB abre/fecha, L3 pausa, LT/RT faixa, L3+LT/RT
  volume), como na 0.4.89.
- Correção do loop Reconectando a 0,00% da 0.4.90 mantida.
- Plugin v23, regras v29. Quem já tem o plugin atualiza o
  arquivo dele em Configurações > Segundo plano e reinicia
  uma vez. Rollback ainda não confirmado no console do
  testador; se crashar de novo, mandar
  `som360-plugin-sonda.txt` + `Som360Plugin.log`.

## Novidades 0.4.92 — plugin v24 (menu desenhado religado corrigido)

- Causas concretas da v22 achadas fora do console e corrigidas:
  os stubs dos hooks violavam a ABI (salvos/struct dentro da área
  de parâmetros do chamado, callee-saved truncados em 32 bits e
  argumentos de pilha do VdSwap lidos do lugar errado) e a divisão
  do fluxo de desenho por terços de linhas estourava o teto do
  primeiro segmento, então o menu nunca desenhava e só saía a
  notificação. Stubs novos respeitam a ABI (salvos/struct fora da
  área de parâmetros, `std`/`ld`, args de pilha copiados certos,
  gate no stub: em latch é tail-call puro para o anterior) e a
  divisão do fluxo agora é por contagem de pacotes.
- Dois caminhos com gates exatos: encadeado no detour já presente
  (provável GodStix, chamado primeiro) ou caminho livre sem detour
  (sonda do testador Jaum: VdSwap com palavras esperadas e XInput
  sem detour), com trampolim do original; a captura de botões só
  instala se o prólogo do XInput passar na allowlist estreita, senão
  o menu desenhado aparece e os comandos ficam L3/LT/RT.
- **AVISO DE RECUPERAÇÃO: teste só com pendrive de resgate testado.**
  Se crashar, volte pelo resgate e mande o
  `som360-plugin-sonda.txt` da pasta do app. Ainda não provado em
  console real.
- Quem já tem o plugin: atualize pelo app, depois Configurações >
  Segundo plano (plugin) > **Atualizar o arquivo do plugin**,
  reinicie uma vez, toque uma música, saia pra dash/jogo e aperte
  **LB+RB**.
- Regras v29 mantidas.

## Novidades 0.4.93 — plugin v25 (mínimos da auditoria)

- Relê as palavras imediatamente antes de cada flip/patch, prazo
  também na drenagem da captura (fail-open), painel limitado ao
  raster (720×480 nunca publicava), latch sem resetar o desenho em
  andamento, log com pacotes por segmento e desenho só com endian 0
  até provar o outro. Mesmo aviso da 0.4.92: **teste só com
  pendrive de resgate testado**, ainda não provado em console real.

## Novidades 0.4.94 — plugin v26 (menu/pop-up opacos + botões verdadeiros)

- Relato do Jaum na 0.4.93: menu desenhado transparente e
  nenhum botão funcionava. Causa provável: a captura não
  instalou no caminho livre (allowlist do XInput) e o rodapé
  fixo prometia A/B/setas, ignorados sem captura para não
  vazar para a dash/jogo. Agora o rodapé diz os botões que
  valem de verdade: com captura "A pausar · B fechar · setas
  faixa/volume · LB+RB fechar"; sem captura "L3 pausar · LT
  anterior · RT próxima · L3+LT/RT volume · LB+RB fechar".
  Log da decisão com `indice_problema`/`destino_detour` e
  heartbeat com `captura_instalada`/`dono`.
- Menu opaco no tema, layout da prévia: 480×224, capa
  quadrada com equalizador, título grande, artista • álbum,
  progresso com tempos, controles circulares sólidos, volume
  em barra. Fundo denso (dither Bayer 6/16) + borda/capa/
  controles sólidos, ~53,8–55,4 mil pacotes/quadro (teto
  60.000, ~5,9–8,3 ms só com o menu aberto; pode baixar o
  FPS e volta ao fechar). Não é 100% sólido como a prévia
  (107.520 pacotes): limite honesto do MEM_WRITE por pixel.
- Pop-up sólido 288×60 na cor do painel do tema (relato do
  degê: transparente ilegível), 17.052 pacotes/quadro (teto
  18.000, ~1,9–2,6 ms enquanto visível; "fica na tela" custa
  FPS contínuo no jogo).
- Sonda somente leitura da aba Mídia/Guide incluída (etapa
  segura 1: só registra; nenhum item novo na aba Mídia).
- **AVISO DE RECUPERAÇÃO: teste só com pendrive de resgate
  testado.** Se crashar, volte pelo resgate e mande o
  `som360-plugin-sonda.txt` e o `Som360Plugin.log`. Ainda não
  provado em console real.
- Quem já tem o plugin: atualize pelo app, depois
  Configurações > Segundo plano (plugin) > **Atualizar o
  arquivo do plugin**, reinicie uma vez, toque, saia pra
  dash/jogo e aperte **LB+RB**.
- Regras v29 mantidas.

## Novidades 0.4.95 — plugin v27 (pop-up só tocando)

- Relato do degê: o pop-up aparecia com a última música ao
  iniciar o console, antes de abrir o app, sem nada tocando
  (fila/estado velhos no boot). Agora pop-up desenhado e
  notificação de faixa só com reprodução ativa confirmada
  nesta sessão: app vivo tocando (heartbeat mudando) ou
  plugin com áudio tocando de verdade (faixa aberta = atual
  + callback recente). Ao iniciar sem tocar, nenhum pop-up;
  o modo temporário ganha a janela de 5 s ao começar a tocar
  ou trocar de faixa tocando. Resto igual à 0.4.94.
- Mesmo **AVISO DE RECUPERAÇÃO: teste só com pendrive de
  resgate testado**; se falhar, mande
  `som360-plugin-sonda.txt` + `Som360Plugin.log`.
- Quem já tem o plugin: atualize pelo app, **Atualizar o
  arquivo do plugin**, reinicie uma vez, **LB+RB**.
- Regras v29 mantidas.

## Novidades 0.4.96 — plugin v28 (captura sempre, B fecha)

- Menu aberto captura todos os usuários: botão não vaza para
  dash/jogo (A pausa, **B fecha**, setas faixa/volume); ao
  fechar e soltar, os controles voltam. Combo LB+RB já sai
  zerado no poll do título (não troca de aba ao abrir).
  Lease renovado enquanto aberto, drenagem até neutro,
  combo sem dono não abre em modo captura e trampolim do
  caminho livre expande `bl` de prólogo. Sem captura:
  L3 pausa, LT/RT faixa, B fecha.
- Limites honestos: Guide recebe os botões (menu fecha),
  dash oficial NXE fora da faixa de título e
  `GetKeystroke` ainda não interceptado (sonda somente
  leitura incluída).
- Mesmo **AVISO DE RECUPERAÇÃO: teste só com pendrive de
  resgate testado**; se falhar, mande
  `som360-plugin-sonda.txt` + `Som360Plugin.log`.
- Quem já tem o plugin: atualize pelo app, **Atualizar o
  arquivo do plugin**, reinicie uma vez, **LB+RB**, **B**
  fecha e confira que a dash/jogo não mexeu.
- Regras v29 mantidas.

## Novidades 0.4.97 — plugin v29 (música continua ao sair)

- Relato do degê: a música baixou toda, ele saiu do app e
  parou; e ao ligar tocava sozinha a última. Agora a atual
  entra no preparo mesmo sem a fila da rádio, cache com todos
  os bytes conta completo e sair pelo app
  (Desligar/Reiniciar) prepara a atual e grava a fila antes
  de fechar, para continuar na dash de onde estava.
- Plugin: áudio só com sessão ativa nesta ligação (app
  aberto ou comando de tocar do menu); ao ligar, sem abrir o
  app, não toca sozinho. Episódio de áudio esgotado re-arma
  após 60 s devendo tocar.
- Mesmo **AVISO DE RECUPERAÇÃO: teste só com pendrive de
  resgate testado**; se não continuar, mande
  `som360-plugin-sonda.txt`, `Som360Plugin.log` e
  `som360.log` da pasta do app.
- Quem já tem o plugin: atualize pelo app, **Atualizar o
  arquivo do plugin**, reinicie uma vez, toque, deixe baixar
  toda e saia pra dash: tem que continuar.
- Regras v29 mantidas.

## Novidades 0.4.99 — plugin v31 (menu sem flicker)

- Relato do Jaum: Series360 com menu desenhado funcionando,
  mas flickando às vezes; Aurora não abriu daquela vez.
- Correções anti-flicker: imagem anterior desenha enquanto a
  nova monta (versão muda a cada segundo com a posição),
  slot de cache por front buffer, época só na troca de
  título, desenho em todo quadro de 60 Hz com limite por
  front/slot, worker montando todos os fronts conhecidos
  (double/triple buffering) e contiguidade provada por front.
- Aurora: contadores por motivo de quadro pulado no log de
  heartbeat (saída/parse/endian/física/lock/snapshot/cache/
  anel/rate) para diagnosticar com dado.
- Segurança igual à 0.4.98: caminho livre recusado (menu por
  notificação), desenhado só no detour exato. **Teste só com
  pendrive de resgate testado**; ainda não provado em
  console real.
- Quem já tem o plugin: atualize pelo app, **Atualizar o
  arquivo do plugin**, reinicie uma vez, LB+RB na dash/jogo.
- Regras v29 mantidas.

## Novidades 0.4.109 — controle pelo celular, sem plugin

David removeu o plugin que travava a dash e pediu o controle
pelo celular. Configurações > **Controle pelo celular** liga um
site local servido pelo app aberto e mostra QR com token
aleatório da sessão (nunca vai para o log). No mesmo Wi-Fi/rede,
a página busca música, toca resultado, adiciona à fila, escolhe
da fila e controla pausa, anterior/próxima, −10/+30, volume,
repetir e aleatório. Uma conexão por vez, timeouts curtos,
pedido com teto e POST com cabeçalho próprio; comandos executam
na thread principal. Sem menu residente e sem mexer no
`launch.ini`: fechou o app, o site acaba. Plugin v37 e regras
v29 ficam iguais para quem já usa; quem removeu não precisa
reinstalar para usar o controle. Ainda não provado em console
real: atualizar pelo app, abrir Configurações > Controle pelo
celular, ler o QR no mesmo Wi-Fi e testar buscar/tocar/pausar.

## Novidades 0.4.108 — menu removido, boot inerte (plugin v37)

Menu removido por decisão após tela preta ao reabrir, menu
que nunca apareceu/congelou a dash e congelamento no
avatar: plugin v37 não instala hooks de desenho/captura,
não lê botões (LB+RB não abre nada), menu sempre 0 e só
notificação com o nome da música. Controle pelo celular
em etapa seguinte, não nesta versão. Boot inerte até prova
(troca de título ou heartbeat do app), sem fallback por
tempo. App com saída contida unificada ao
atualizar/reiniciar, fsync no atualizador, confirmação de
abertura após ~10 s de quadros e splash de carregamento.
Regras v29 intactas. Não provado em console real; teste só
com pendrive de resgate testado.

## Novidades 0.4.107 — correção do decoder (plugin v36)

Correção enviada pelo David no código-fonte e revisada antes
de integrar: quando o FFmpeg pede para drenar quadros antes
de aceitar um pacote de áudio (`EAGAIN`), o app agora mantém
o pacote, drena e reenvia o mesmo pacote, em vez de descartar
esse pedaço da música. O flush do fim da faixa segue a mesma
regra. Plugin v36 e regras v29 inalterados; quem já atualizou
o arquivo do plugin na 0.4.106 não precisa atualizar de novo
nem reiniciar por esta versão. Ainda não provado em console
real: toque uma música inteira e, se der, uma local de outro
formato (MP3/FLAC/Opus/WMA).

## Novidades 0.4.106 — plugin v36 (fail-safe da captura)

Relato na 0.4.105: boot ok, menu desenhado não apareceu e a
dash congelou depois do **LB+RB**. A captura ativa zerava os
botões de todos os controles com o prazo renovado para
sempre; se o menu desenhado não está visível, a dash parece
congelada. Agora a captura ativa tem prazo de vida útil:
sem comando do menu há 20 s ou sem desenho avançando há
2 s, o menu fecha sozinho, os controles voltam para a
dash/jogo e sai um aviso. Menu desenhado e botões iguais:
**LB+RB** abre/fecha, **seta cima = volume +**, **seta
baixo = volume −**, A pausa, esquerda/direita trocam de
faixa, **B fecha e os controles voltam**. Comando recente
renova o prazo. Regras v29 mantidas; teste só com pendrive
de resgate testado, ainda não provado em console real.

## Novidades 0.4.105 — plugin v35 (transição contida)

Correção dos relatos de tela preta ao trocar de música e
fechar o app para a dash, travamento ao ouvir música e dash
congelada ao ligar (causa provável, hipótese ainda não
provada em console real: plugin ativo na transição e app
travando na saída/troca). Plugin **inerte** com o app
aberto, troca de título pendente ou quarentena — hook não
lê/publica front, não zera botões, não desenha; anterior
(ex.: GodStix) chamado primeiro, intocado. Flips só com a
**dash estável**, quarentena de boot de **10 s** e de troca
de título de **5 s**, sem XNotify, sem re-registro de áudio
e sem menu/captura nela; menu não abre dentro do app. Fora
disso o menu desenhado continua: **LB+RB**, captura após
desenhar, **seta cima/baixo = volume**, L3 pausa, LT/RT
faixa, **B fecha e os controles voltam**. App: trocar de
faixa sem esperar o download anterior na tela; fechar com
flush de **~3 s** no máximo, sem pré-decodificar na tela,
feeder e cliente de áudio fechados antes de voltar para a
dash. Quem está em versão antiga (ex.: 0.4.100) atualiza
pelo app para a 0.4.105 antes de concluir que continua
travando; se travar nela, mande `som360.log` e diga onde
trava (abrir, tocar, trocar ou sair). **Se congelar ao
ligar:** desligue, troque para o pendrive de resgate
testado e ligue de novo (dash volta, jogos/app no HD
intactos); atualize só depois. Teste: atualize pelo app,
**Atualizar o arquivo do plugin**, reinicie uma vez, espere
a dash estabilizar, toque, troque de música, feche para a
dash, LB+RB, setas de volume, B fecha. Se repetir, mande
`som360-plugin-sonda.txt`, `Som360Plugin.log` e
`som360.log`, e se a música continuou. Regras v29 mantidas.
Ainda não provado em console real; teste só com pendrive de
resgate testado.

## Novidades 0.4.104 — plugin v34 (menu desenhado testável)

Depois do rollback seguro da v33, o menu desenhado volta
para teste do jeito mais contido: desenho **só no menu
manual** (LB+RB), e só pelo caminho encadeado exato (ex.:
GodStix no caminho); sem esse caminho, vale a notificação.
O pop-up de troca de faixa continua sendo a **notificação**
do sistema. **Quarentena de 5 s** depois de ligar e depois
de cada troca de título, carga do anel não recusa mais o
desenho, e a **captura só liga depois que o menu desenha**:
com o menu aberto, **seta cima = volume +, seta baixo =
volume −**, L3 pausa/retoma, LT/RT faixa, **B fecha e os
controles voltam**; se não desenhar, fallback por
notificação com os controles livres. Diagnóstico novo no
log (dump do anel/front e motivo de não desenhar). Música
em segundo plano igual. Quem já tem: atualize pelo app,
**Atualizar o arquivo do plugin**, reinicie uma vez, espere
a dash estabilizar (>5 s), toque, saia para a dash, LB+RB,
setas para o volume, B fecha; depois igual no jogo. Se não
aparecer, mande `som360-plugin-sonda.txt` e
`Som360Plugin.log`. Regras v29 mantidas. Ainda não provado
em console real; teste só com pendrive de resgate testado.

## Novidades 0.4.103 — plugin v33 (rollback do desenho)

Relatos na v32: menu desenhado não aparece, chuvisco/
estática congelada ao voltar para a dash com música e jogo
em tela preta. Plugin v33 não instala hook nenhum de
desenho/captura (GodStix intocado); menu/pop-up voltam para
a notificação (LB+RB, L3 pausa, LT/RT faixa, L3+LT/RT
volume, B fecha) e a música em segundo plano continua
igual. Menu desenhado desligado de propósito até redesenho
provado fora do console. Quem já tem: atualize pelo app,
**Atualizar o arquivo do plugin**, reinicie uma vez (hooks
da v32 só saem no reboot), toque, volte para a dash e abra
um jogo. Regras v29 mantidas. Ainda não provado em console
real; teste só com pendrive de resgate testado.

## Novidades 0.4.102 — plugin v32 (threads separadas)

Feeder/decodificador/download/miniaturas/pré-decodificação
cada um na sua hardware thread, abertura sem IO síncrono,
pré-decodificação pausando sempre, download do plugin sem
apagar o anterior e Atualizar reconhecendo aliases
Usb0:/Hdd1:. Inclui a 0.4.101. Ainda não provado em console.

## Novidades 0.4.102 — plugin v32 (app mais leve)

App mais leve (ícones do trilho, miniaturas, IO da fila,
repetição do D-pad) e Segundo plano reconhecendo launch.ini
também na pasta DashLaunch, nossa linha com comentário `;` e
download do arquivo do plugin ao abrir a tela. Plugin v32 e
regras v29 iguais. Ainda não provado em console real.

## Novidades 0.4.100 — plugin v32 (sem congelar na dash)

- Relatos: David (Series360 com GodStix encadeado) com a tela
  congelando ao abrir o menu; Jaum crashando na dash.
- Causas prováveis: captura ligando ao abrir, antes de provar
  desenho (desenho pulando todo quadro = dash em neutro total
  com lease renovado, parecendo congelada), e desenho com
  rate por slot/front (até ~250-380/s de 53-55 mil pacotes
  MEM_WRITE) numa fila rasa de dash a 60 Hz.
- Correções: captura só depois do 1º quadro de menu desenhado
  nesta abertura (sem desenho em ~500 ms = fallback
  notificação, botões L3/LT/RT/B valendo, controles livres,
  motivo dominante no log); rate global ≥16,7 ms entre
  desenhos; bloco do anel já carregado (pacotes não-NOP do
  GodStix) pula o quadro; swaps lentos sustentados desligam
  o desenhado nesta época de título (rearma na troca de
  título); watchdog fecha captura + latch se o VdSwap parar
  ~1,5 s com captura ativa; worker leve (flush só dos bytes
  usados, posição do snapshot a cada 5 s).
- Segurança igual: caminho livre recusado (menu por
  notificação, sem crash), desenhado só no detour exato.
  **Teste só com pendrive de resgate testado**; ainda não
  provado em console real.
- Quem já tem o plugin: atualize pelo app, **Atualizar o
  arquivo do plugin**, reinicie uma vez, toque, LB+RB na
  dash (não pode congelar; sem desenho, controles voltam e
  a notificação aparece), igual no jogo, B fecha.
- Regras v29 mantidas.

## Novidades 0.4.111 — plugin v39 (notificação nunca dentro do app)

Correção do relato de 2026-12-27: tocando no app, a
notificação nativa "Som360: <música>" apareceu do nada, a
tela congelou e o áudio continuou. Causa provável: o plugin
considerava o app fechado se o heartbeat da fila atrasasse
mais de 6 s (stall da UI), assumia a faixa e notificava
dentro do app; aviso pendente também não revalidava na
entrega. Correções: limiar de app vivo 6 → 15 s (sair do app
continua rápido pela troca de título), conteúdo/posição
novos da fila provam vida mesmo com seq igual, aviso de
música pendente descartado se o app estiver aberto (aviso
de sistema do boot pulado preservado), faixa aberta com
identidade id+caminho invalidada ao app abrir ou a fila
trocar a atual, site do controle pelo celular só com sessão
ativa + fila + app fechado, heartbeat da fila por thread
independente no app (mesmo com a tela presa) e watchdog de
gap de quadro no log. Sem hook/menu/captura, GodStix e
`launch.ini` intocados, nada ativado no boot. Quem já tem:
atualize pelo app, **Atualizar o arquivo do plugin**,
reinicie uma vez, toque no app e espere — a notificação não
pode aparecer dentro do app nem a tela congelar. Regras v29
mantidas. Ainda não provado em console real; teste só com
pendrive de resgate testado.

## Novidades 0.4.112 — plugin v40 (atalho fora do app responde)

Inclui a 0.4.111 (notificação nunca dentro do app: limiar
de app vivo 15 s, aviso descartado com app aberto,
heartbeat da fila por thread independente) e corrige o
atalho do controle pelo celular fora do app: fila
vazia/nada tocando na dash, "Sem resposta do Xbox" e
pausar/próxima/volume sem resposta. Causa no código: o
plugin zerava o token do handoff após guardar o hash e a
releitura da config comparava o texto, então a config
"mudava" a cada 2 s, fechava o site e o bind só voltava
após 5 s. Agora compara o hash; o site serve mesmo sem
sessão/nada tocando (mostra fila preparada/atual e toca
pelo atalho; áudio sozinho no boot continua barrado),
ponteiro com fila vazia não rouba pasta com faixas, busca
prefere fila com faixas, handoff de outra cópia vale como
reserva, estado JSON honesto, comando rearma o áudio e o
motivo de não servir vai para log/sonda. Quem já tem:
atualize pelo app, **Atualizar o arquivo do plugin**,
reinicie uma vez, toque no app, saia para a dash/jogo e
abra o atalho: fila aparece e pausar/próxima/volume
respondem. Regras v29 mantidas. Ainda não provado em
console real; teste só com pendrive de resgate testado.

## Novidades 0.4.113 — plugin v41 (notificação sem atraso)

Relato: notificação atrasada e música parando e
recomeçando ao trocar de título. Causa no código: a
quarentena pós-troca de 5 s (v34/v35, feita para o menu
desenhado/captura removidos na v37) bloqueava
faixa/alimentar, episódio de áudio, XNotify e o site do
controle; o anel guarda ~1,37 s, então a música parava
~3,6 s e recomeçava e a notificação só saía após 5 s +
UI inativa. Quarentena pós-troca 5 s → 1 s (anel cobre;
callback morto segue exigindo parado ≥2 s; aviso segue
exigindo UI inativa ≥750 ms; prova de boot mantém 5 s) e
posição de abertura pura host-testada (reassumir retoma
na posição da fila, troca abre do zero). Inclui a 0.4.112
(atalho fora do app) e a 0.4.111 (notificação nunca
dentro do app). Quem já tem: atualize pelo app,
**Atualizar o arquivo do plugin**, reinicie uma vez,
toque uma música, saia para a dash e entre num jogo: sem
parar/recomeçar e notificação em ~2 s. Regras v29
mantidas. Ainda não provado em console real; teste só
com pendrive de resgate testado.

## Novidades 0.4.114 — plugin v42 (site, fila preparada, despausar)

Relatos do David e do degê: site "Reconectando" com
`undefined%`, fila seguinte toda "não preparada",
despausar demorando e notificando de novo, música
travando ao sair e busca sumindo ao escolher música.
A página agora troca sozinha entre app e plugin no mesmo
link; o app pré-baixa as próximas 4 faixas depois que a
atual baixa inteira e prepara para fora do app
(progressivo com o app aberto); despausar aplica na hora
sem notificação repetida; ao sair o plugin abre/preenche
o anel já na transição; a busca é restaurada após a
troca de página. Sem menu/LB+RB/hook. Quem já tem:
atualize pelo app, **Atualizar o arquivo do plugin**,
reinicie uma vez. Regras v29 mantidas. Ainda não provado
em console real; teste só com pendrive de resgate testado.

## Novidades 0.4.115 — plugin v43 (site preto, saída com teto)

Relatos: site do controle preto sem carregar e
congelamento ao colocar música e sair do app. As páginas
só recarregam depois de confirmar o novo dono do site; na
saída limpa o plugin serve o site já, sem esperar o
heartbeat vencer; a saída do app tem teto de ~4 s com
flush/join fora da UI. Sem menu/LB+RB/hook. Quem já tem:
atualize pelo app, **Atualizar o arquivo do plugin**,
reinicie uma vez. Regras v29 mantidas. Ainda não provado
em console real; teste só com pendrive de resgate testado.

## Novidades 0.4.116 — plugin v44 (congelamento jogando)

Relato do David: jogando na versão anterior, após umas
3 músicas congelou jogo e música. Correções no plugin:
anel de áudio com geração e clamp de ocupação (callback
em voo da faixa anterior não desfaz o reset da troca nem
vira espaço livre gigante que martela o disco),
re-registro de áudio só depois que o callback em voo
drena (sem drenar, mantém o cliente), slot atômico,
submit só no mesmo driver, volume sem divisão por
amostra, feeder em rajadas de 4 KiB e menos churn
periódico em jogo (fila 10 s em segundo plano, config
10 s, estado 120 s, log 300 s, site poll 3 s; troca de
título força a leitura). Sem menu/LB+RB/hook. Quem já
tem: atualize pelo app, **Atualizar o arquivo do
plugin**, reinicie uma vez, só com pendrive de resgate
testado; toque música, entre num jogo e passe de
3 músicas. Regras v29 mantidas. Ainda não provado em
console real.

## Novidades 0.4.117 — plugin v45 (site em jogo sem acúmulo)

Segunda parte da correção do congelamento jogando: com
o site do celular aberto, cada poll era uma conexão nova
e o plugin fechava primeiro, acumulando sockets em
TIME_WAIT no pool do Xbox. Agora o plugin espera o
celular fechar após a resposta (teto de 1,5 s), as
páginas têm trava de fetch em andamento, o passo do
controle para sem progresso (sem select em churn), log
de falha no máximo 1 a cada 30 s, bind com backoff e
reserva de config a cada 60 s. Inclui a 0.4.116. Quem
já tem: atualize pelo app, **Atualizar o arquivo do
plugin**, reinicie uma vez, só com pendrive de resgate
testado; passe de 3 músicas jogando, se der com o site
aberto. Regras v29 mantidas. Ainda não provado em
console real.

## Novidades 0.4.118 — só app (plugin v45 igual): sonda Guide decisiva

Passo seguro rumo ao item Som360 na aba Mídia do Guide/Home
(igual ao GodStix): **nenhum item/hook novo nesta versão** —
só a sonda de leitura que o plugin v45 já fazia, agora
decisiva numa foto. Em Configurações > Segundo plano
(plugin), a linha Guide/Mídia vem primeiro sem cortar, e o
detalhe (A) começa pelo Guide dentro das 12 linhas da tela:
vez 1/2, etapa, decisão traduzida, classes 421/714/745/855,
hud, ordinais e estabilidade. Se faltar a vez 2, a tela
instrui: abrir um jogo/app, esperar 5 s, voltar ao Som360 e
fotografar. Plugin v45 byte a byte igual ao da 0.4.117 (sem
atualizar arquivo do plugin nem reiniciar por esta versão);
GodStix/`launch.ini` intocados, regras v29 mantidas. Ainda
não provado em console real.

## Novidades 0.4.119 — só app (plugin v45 igual): 855 branch exato numa foto

A foto da sonda Guide vez 2 na 0.4.118 mostrou
421/714/745/855 todos **branch**, decisão de não instalar
(branch no 855), hud presente, 44/44, essenciais 4/4 e
estabilidade igual. Decisão: **não instalar hook/item do
branch 855 sem ver os dados exatos** — nesta versão não há
item nem hook novo e o menu continua removido. O app só lê
o `som360-plugin-sonda.txt` que o plugin v45 já gravou e,
em Configurações > Segundo plano (plugin) > linha
Guide/Mídia (A), mostra numa foto o endereço, as 8
palavras, `branch_nas_4` e `branch_destino` do 855, e
`branch_nas_4`/destino de 421/714/745, dentro das 12
linhas da tela. Plugin v45 byte a byte igual ao da
0.4.118 (sem atualizar arquivo do plugin nem reiniciar
por esta versão); GodStix/`launch.ini` intocados, regras
v29 mantidas. Ainda não provado em console real.

## Novidades 0.4.120 — só app (plugin v45 igual): Guide branco

Relato do degê (2026-12-27): Painel Xbox (Guide) branco por
cima do Som360 tocando, congelado. Causa provável no código:
timeout ao apresentar quadro encerrava o app, e a saída com
teto podia encerrar/relançar com a Guide aberta — o xsdk
provou no console que encerrar o título com a Guide aberta
trava o painel. Agora apresentar quadro nunca é fatal (espera
e tenta de novo, logando status e Guide aberta/fechada); com
a Guide aberta o app só apresenta a tela atual, sem input,
IO, capa/miniatura ou comando do celular na UI; e a saída só
encerra/relança depois que ela fechar, com o teto de 4 s
contando do fechamento. Plugin v45 byte a byte igual (sem
atualizar arquivo do plugin nem reiniciar por esta versão);
GodStix/`launch.ini` intocados, regras v29 mantidas. Teste:
tocar uma música, abrir o Guide/Home por cima do app,
esperar, fechar com B/Home e confirmar que o painel desenha
e o app continua. Ainda não provado em console real.

## Novidades 0.4.121 — observador Guide (plugin v46)

A foto da sonda vez 2 provou a entrada 855 do sistema como
wrapper normal de 16 bytes, sem detour. O plugin v46, só
depois da sonda vez 2 estável neste boot, com a Guide
fechada, sem troca de título e com o app fechado, registra
somente leitura as criações de cena do sistema (chamador e
argumentos crus) para identificar a cena da Guide — etapa
seguinte rumo à linha Som360 na aba Mídia. **Sem item novo
na Mídia, sem menu/LB+RB**, GodStix/`launch.ini` intocados;
qualquer divergência do esperado recusa sem escrever.
Atualize pelo app, atualize o arquivo do plugin em
Configurações > Segundo plano e reinicie uma vez, só com
pendrive de resgate testado. Teste: sair para a dash,
esperar 15 s sem abrir a Guide, abrir/fechar a Guide 3× na
dash e num jogo, voltar ao Segundo plano > linha Guide obs
(A) e fotografar. Ainda não provado em console real.
