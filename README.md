# Louvor JA — app Android

App offline com o acervo do LouvorJA desktop: álbuns, músicas com letra
sincronizada e a Bíblia em 12 traduções.

Não é uma conversão do `LouvorJA.exe` — aquele é um binário Delphi/VCL Win32 e
não tem como virar APK. O que se reaproveita aqui são os **dados**, que já
estavam numa camada desacoplada do executável.

> A **Bíblia de Estudo** (Android e Windows), que liga cada versículo aos
> escritos de Ellen G. White e dos pioneiros, mora no repositório
> [Wiserjr/biblia-egw](https://github.com/Wiserjr/biblia-egw). Ela baixa as
> traduções do catálogo deste app e tem releases próprias.

## Baixar

Dois apps saem deste código, **cada um no seu repositório**, com versão própria:

| App | Baixar | Tamanho |
|---|---|---|
| **Louvor JA** — acervo completo e Bíblia | [Última versão](https://github.com/Wiserjr/louvorja/releases/latest) | 45–49 MB |
| **Hinários** — só os dois hinários | [Última versão](https://github.com/Wiserjr/hinarios/releases/latest) | 17–21 MB |

Em cada release há três APKs; na maioria dos celulares atuais é o `arm64-v8a`.
Os dois se atualizam sozinhos pelo próprio app. O código-fonte dos dois está
neste repositório; o [Wiserjr/hinarios](https://github.com/Wiserjr/hinarios)
guarda só as versões do Hinários, para que ele tenha o seu próprio *Latest* e o
seu próprio link de download.

> As versões 1.0.11 e 1.0.12 do Hinários ficaram aqui, em
> [`hinarios-v1.0.11`](https://github.com/Wiserjr/louvorja/releases/tag/hinarios-v1.0.11)
> e [`hinarios-v1.0.12`](https://github.com/Wiserjr/louvorja/releases/tag/hinarios-v1.0.12).
> Quem as tem instalada recebe a próxima por aqui, e dali em diante o app passa a
> consultar o repositório novo.

## O que vem de onde

| Origem | Destino |
|---|---|
| `config/database.db` (91 MB) | `assets/louvorja_pt.db.gz` (19,7 MB) |
| `config/capas/*.bmp` (3,8 MB) | `assets/capas/*.webp` (293 KB) |
| `config/musicas/**` (14 GB) | pasta copiada para o celular, ou download |
| `config/imagens/**` (0,41 GB) | idem |

O catálogo tem 75 álbuns em 9 categorias, 1.889 músicas (incluindo os 601 hinos
do Hinário Adventista e os 613 do de 1996), 59.520 linhas de letra com tempo,
373.249 versículos em 12 traduções e as coletâneas on-line: 5 canais, 16
playlists e 1.150 vídeos.

### Sobre os caminhos de mídia

O catálogo guarda o caminho no formato da API (`musics/pt/Álbum/Faixa.mp3`), que
desde a versão 26.9 do programa é idêntico ao `files.dir` do banco local. A
instalação no Windows, porém, manteve os nomes de pasta antigos — a tradução
`musics/pt→musicas`, `images→imagens`, `covers→capas` vive em
`ferramentas/caminhos.py` e existe só do lado do PC. No celular, caminho do
catálogo, caminho na pasta copiada e caminho de download são a mesma string.

## Ferramentas (pasta `ferramentas/`)

Rodam no computador onde o LouvorJA está instalado.

Regerar o catálogo a partir do banco original:

```bash
python ferramentas/build_db.py
```

Levar **todos os fundos dos slides** para o celular, sem áudio:

```bash
python ferramentas/empacotar.py --so-imagens --reduzir --destino "D:\LouvorJA"
```

As imagens são selecionadas junto com os álbuns, então quem empacota parte do
acervo fica com parte dos fundos — e as demais músicas passam a buscá-los na API
durante a reprodução. São 1.003 imagens; `--reduzir` recomprime os JPEG e o
conjunto cai de **343 MB para 161 MB**. Os 4 PNG ficam intactos, porque
convertê-los mudaria a extensão que o catálogo referencia.

A **Bíblia Livre** não vem do `database.db`: o `build_db.py` a injeta direto no
catálogo, lendo `ferramentas/blivre_*_vpl.zip` por meio de `ferramentas/blivre.py`.

Isso é deliberado. O `database.db` é artefato do instalador — toda atualização do
programa base o substitui, e quando a tradução era importada nele, sumia junto
sem erro nenhum: o build seguia, o APK compilava e a Bíblia Livre não estava lá.
Sendo entrada do build em vez de alteração da origem, ela não tem como sumir.

O `importar_blivre.py` continua existindo para quem quiser a tradução também no
**programa Windows** — e ali a importação segue sendo apagada a cada atualização.

Conferir se o catálogo embarcado está completo, antes de publicar:

```bash
python ferramentas/conferir_catalogo.py
```

Ele lê o `assets/louvorja_pt.db.gz` — o arquivo que de fato vai no APK — e
reprova se faltar tradução. Existe porque a atualização do programa base
substitui o `database.db` do desktop e apaga as edições da **Bíblia Livre**
importadas pelo `importar_blivre.py`: depois disso tudo continua compilando e a
release sai sem elas. Reimporte e regere o catálogo sempre que o programa base
for atualizado.

O `ferramentas/louvorja_pt.db` que sai daí **não é versionado** — são 64 MB que
mudam por inteiro a cada geração. Quem clonar o repositório precisa rodar o
comando acima para tê-lo. Versionado fica só o `assets/louvorja_pt.db.gz`, que
é o que o app carrega.

Ver os álbuns disponíveis e o tamanho de cada um:

```bash
python ferramentas/empacotar.py --listar
```

Montar a pasta para copiar ao celular (aceita `1,4,7-12` ou `todos`):

```bash
python ferramentas/empacotar.py --albuns 4,21,663 --destino "D:\LouvorJA"
```

Simular antes, só para ver o tamanho:

```bash
python ferramentas/empacotar.py --albuns todos --simular
```

Depois copie a pasta para o celular e aponte para ela em **Ajustes → Pasta das
músicas**. Álbuns adicionados depois são reconhecidos sem atualizar o app.

## Acessibilidade e compartilhamento

**Ouvir a Bíblia.** O leitor lê o capítulo em voz alta pela síntese do próprio
Android, destacando na tela o trecho corrente. Vale para as **doze traduções** —
uma Bíblia gravada serviria apenas a versão gravada, e as de mercado são
licenciadas e não podem ser embutidas aqui.

A qualidade depende quase inteiramente de **qual voz** o aparelho usa, e o padrão
do sistema costuma ser o pior dos instalados. Por isso há uma tela própria
(*Ajustes → Voz da leitura*, ou o ícone na Bíblia) para escolher motor e voz, com
um botão que fala uma frase para comparar. As vozes de **rede** são sintetizadas
pelo Google e soam bem mais naturais, mas exigem internet; as **offline** rodam
no aparelho. A lista põe pt-BR antes de pt-PT e as de rede primeiro.

Duas outras decisões afetam o resultado: o número do versículo **não** é falado
por padrão (dizer "um ponto" antes de cada frase quebra a leitura, e há um
interruptor para quem quiser), e os versículos são emendados em blocos de ~350
caracteres para as frases fluírem em vez de pararem a cada ponto final.

**Tamanho da letra** ajustável de 13 a 31 — o mesmo requisito de acessibilidade
visto pelo outro ângulo.

**Busca no texto bíblico**, sobre os 373.249 versículos.

**Compartilhar versículos como imagem.** O cartão é montado sobre uma das 21
fotos que vieram do próprio acervo (o grupo `generico_*` dos fundos de projeção,
recortado em quadrado e etiquetado por tema). A escolha da imagem segue o
**assunto do versículo**: palavras como "criou", "céus" e "terra" puxam um fundo
de criação; "luz", "paz", "força", "amor", "caminho", "louvor" e "cuidado" têm
cada um o seu conjunto. É heurística por palavra-chave, não classificação
semântica — e por isso um toque troca a imagem, que é a garantia real de que o
cartão fica do jeito de quem envia.

O cartão é capturado por `RepaintBoundary`, então o PNG é exatamente o que
apareceu na tela. Sai sempre em 1080×1080, qualquer que seja a densidade do
aparelho.

**Versículo do dia** no topo da aba Bíblia. O calendário vem da YouVersion, mas
só as *referências* — 366 coordenadas de livro, capítulo e versículo num arquivo
de 30 KB, buscado uma vez no PC por `ferramentas/votd.py`. O texto sai do banco
offline, na tradução que o usuário estiver usando. Por isso o recurso não pede
rede no aparelho, não leva chave de API dentro do APK e vale para as doze
traduções, em vez de ficar preso a uma. Toque abre o capítulo no leitor; o ícone
leva ao cartão de imagem.

**Compartilhar como texto** também, com a referência e a sigla da tradução. E no
player, o título ou a letra inteira da música.

## Hinários

A primeira aba reúne os dois hinários adventistas — o atual (601 hinos) e o de
1996 (613) — na forma do site [app.louvorja.com.br](https://app.louvorja.com.br/):
um seletor entre as duas edições, a busca por número ou nome e, para cada hino,
as mesmas opções do menu de lá.

| No site | No app |
|---|---|
| Executar → Cantado | toca a gravação com as vozes, com a letra sincronizada |
| Executar → Playback | toca só o acompanhamento, com os tempos de letra próprios dele (`ms_pb`) |
| Executar → Sem Áudio | os slides na tela, passados à mão |
| Executar → Letra | o hino inteiro em estrofes, para ler, com tamanho ajustável |
| Arquivo Cantado / Playback | baixa o MP3 para usar sem internet |

Os hinários continuam aparecendo na aba Álbuns; a aba própria existe porque o
uso é outro. No culto se procura o hino **pelo número anunciado**, e a pergunta
seguinte é *como* cantá-lo.

- **Busca por número** casa pelo começo e estreita enquanto se digita: "4"
  mostra o 4 e os 40; "43" põe o 43 no topo, seguido de 430 a 439. Enter com um
  número exato abre o hino direto.
- **Busca por nome** ignora acento, caixa e pontuação — os títulos são
  irregulares entre as edições ("Ó, Adorai o Senhor" em 1996, "Ó Adorai o
  Senhor" no atual) — e aceita as palavras em qualquer ordem.
- **O hinário escolhido é lembrado**: quem usa o de 1996 na sua igreja não
  precisa escolhê-lo toda vez. O termo digitado vale nos dois, então dá para
  comparar as edições com um toque.
- **Cantado e Playback baixam o que falta e tocam em seguida.** O MP3 fica no
  aparelho para a próxima vez. O menu do hino diz antes do toque se vai tocar
  na hora ou baixar primeiro, com o tamanho.
- **A letra na leitura vem dividida em estrofes.** O acervo separa as estrofes
  com um slide de texto vazio que a projeção não exibe (`exibe_slide = 0`); a
  tela de leitura lê todas as linhas justamente para aproveitar essa divisão.

O player ganhou o modo sem áudio para todo o acervo, não só os hinos. Ele
também assume quando o áudio não está no aparelho: antes a tela ficava parada
no instante zero, sem verso nenhum; agora a letra pode ser passada à mão
enquanto o aviso oferece baixar e tocar. O modo escolhido — cantado, playback
ou sem áudio — vale para a fila inteira, porque quem canta com o playback quer
o playback também no hino seguinte.

## Busca

O campo no topo da aba Álbuns varre o acervo inteiro: devolve **álbuns e
músicas** na mesma tela, cada faixa acompanhada do álbum de origem — "Santo,
Santo, Santo!" sozinho não diria que é do Hinário. Um termo numérico também casa
com o número da faixa, que nos hinários é o número do hino.

## Coletâneas on-line

Os vídeos do YouTube que o programa lista numa aba própria. A navegação inteira
— canais, playlists, vídeos — funciona **sem rede**, porque as miniaturas vêm
embutidas no catálogo: o banco de origem já as guardava em base64, e aqui elas
viram BLOB (4,4 MB de texto em ~3,3 MB de bytes). Só a reprodução exige conexão,
e acontece dentro do app pelo player oficial embutido do YouTube.

Detalhe da origem: o rótulo das miniaturas diz `image/png` mas os bytes são
JPEG. Guardar os bytes crus e deixar o decodificador identificar evita depender
desse rótulo.

## Baixar em lote

**Ajustes → Baixar músicas** permite escolher um álbum, uma categoria inteira ou
todo o acervo. O tamanho é estimado antes de começar e conta **apenas o que
falta** — quem já copiou metade à mão não deve ver 8 GB anunciados.

No topo da tela se escolhe **o que baixar: cantado, playback ou os dois**. O
padrão é só o cantado, para ninguém baixar o dobro sem perceber. Com os dois,
cada música entra com a cantada seguida do playback, e não todas as cantadas
antes de todos os playbacks: interrompido no meio, o lote deixa hinos
completos, prontos para qualquer dos dois usos. Para os dois hinários são 1.214
cantados e 1.213 playbacks — só o hino 515 do atual não tem playback.

O catálogo não informa o tamanho dos playbacks, então a estimativa usa o da
faixa cantada, de duração parecida. O contador de espaço usado, esse, soma
o tamanho real de cada arquivo gravado.

A fila vive fora das telas (`FilaDownload`), então sair da tela não interrompe um
lote de centenas de arquivos.

Três decisões moldam o comportamento:

- **Uma por vez, com pausa entre elas.** Em paralelo, doze barras andariam
  devagar ao mesmo tempo e o conjunto pareceria travado — além de multiplicar a
  carga no servidor de quem hospeda o acervo. O app também se identifica no
  `User-Agent` em vez de ir anônimo como `Dart/3.x`.
- **Retentativa com espera crescente** (2 s, 6 s, 15 s) para falhas
  *temporárias*. Num lote de 1.600 arquivos, conexão cortada não é exceção, é
  rotina. Erros definitivos — permissão, arquivo ausente no servidor — não são
  repetidos, porque insistir só perderia tempo.
- **Motivo registrado, sempre.** Cada falha guarda o porquê, e a tela agrupa por
  causa: "1.200 × Rede: connection closed" informa muito mais que mil linhas
  iguais. Sucessos e falhas são contadores separados — somá-los produzia
  "1635 de 1635" ao lado de "1252 falharam".

### O destino é escolhido por verificação

`getExternalStorageDirectory()` aponta para `Android/data/<pacote>/files`, que
pertence ao **UID da instalação**. Uma desinstalação seguida de nova instalação
deixa a pasta antiga com o UID anterior, e o novo processo recebe
`Permission denied` até para checar se ela existe — todo download falha.

Por isso o app tenta o externo, **grava um arquivo de prova** e, se qualquer
etapa falhar, cai para o armazenamento interno. Os Ajustes mostram qual está em
uso, porque uma troca silenciosa faria o espaço sumir de outro lugar.

### Reconhecimento da pasta copiada

Cada arquivo entra no índice com **duas chaves**: o caminho completo relativo à
pasta escolhida e o par `pasta/arquivo`. A segunda existe porque o
reconhecimento não pode depender de qual nível você apontou no seletor — escolher
a pasta que contém `musics/pt/...` ou a própria `pt` mudaria todas as chaves. O
sufixo casa nos dois casos, e também quando parte da mídia foi copiada com o
layout antigo (`musicas/Álbum/Faixa.mp3`).

Os Ajustes mostram quantas faixas do catálogo a pasta cobre, e um botão refaz a
varredura depois de você copiar mais álbuns — o índice é um retrato do momento da
escolha, não um observador do sistema de arquivos.

## Atualização automática pela API

O app compara sua versão de acervo com a publicada e traz o que houver de novo:

    GET /json_db/config          versão publicada (version_number)
    GET /json_db/pt_categories   índice: categorias -> álbuns
    GET /json_db/album_{id}      faixas do álbum
    GET /json_db/music_{id}      caminhos de mídia e letra completa

**A sincronização nunca apaga.** O índice publicado traz apenas as cinco
categorias de coletânea; os dois hinários, a Doxologia e as Infantis existem só
no catálogo extraído do desktop. Espelhar o remoto destruiria a maior parte do
acervo — por isso tudo é upsert.

Faixas novas entram primeiro incompletas (o índice do álbum não traz mídia nem
letra) e são completadas por `music_{id}` num segundo passo. Um toque longo em
"Versão do acervo" refaz a sincronização mesmo com o catálogo em dia.

## Arquitetura

- **Dois bancos, de propósito.** `louvorja_pt.db` é o catálogo, somente leitura,
  substituível por inteiro quando o acervo mudar. `usuario.db` guarda favoritos e
  o índice de mídia, e sobrevive à troca do catálogo.
- **Caminhos relativos.** O catálogo nunca guarda caminho absoluto, então o mesmo
  banco serve para qualquer aparelho, com a mídia onde couber.
- **SAF em vez de permissão de armazenamento.** O usuário escolhe a pasta pelo
  seletor do sistema; o app recebe URIs `content://` e o ExoPlayer os lê direto.
- **Tempos em milissegundos.** A conversão de `'00:01:23'` acontece na geração do
  banco, não durante a reprodução.
- **Capas sempre quadradas.** A arte de origem é quadrada (137×137, e 88×88 nas
  mais antigas). Exibi-la numa célula mais alta com `BoxFit.cover` cortava o topo
  e a base. A célula também é pequena de propósito: perto do tamanho nativo, a
  capa fica nítida em vez de ampliada. Um álbum — Músicas Infantis — não tem
  imagem cadastrada na origem, e ganha uma peça sólida na cor do próprio álbum.
- **Altura fixa para o título na grade.** Sem ela, um título de duas linhas
  empurra o subtítulo e as células da mesma fileira deixam de se alinhar.
- **`exibe_slide = 1` sempre.** As demais linhas são marcadores de tela em branco
  herdados da projeção do desktop, com `ms = 0`; incluí-las faria o player saltar
  para o instante zero no meio da música.
- **Futures memorizados, não resultados.** `Banco.catalogo` guarda o `Future` da
  abertura. Com `_catalogo ??= await _abrirCatalogo()` o await suspende antes da
  atribuição e dois chamadores simultâneos executam a abertura inteira em
  paralelo — foi assim que a limpeza de catálogos antigos passou a falhar.

## Sincronização da letra

`Sincronizador.indiceEm` (`lib/player/sincronia.dart`) reproduz o comportamento
da projeção do desktop:

- durante a introdução instrumental a tela fica limpa;
- o verso permanece até o próximo entrar;
- o último permanece até a música acabar.

Não há tempo arbitrado para "apagar a tela": quando o acervo quer a projeção
limpa, ele traz um slide de texto vazio com horário próprio — são 2.567 deles, e
o algoritmo os devolve como qualquer outro slide.

Verificado contra as 1.886 músicas do acervo: nenhuma lista fora de ordem,
nenhum tempo duplicado (que tornaria um slide invisível), nenhuma música com
verso entrando em 0 ms e nenhuma regressão de índice ao varrer o tempo.
Sete testes em `test/sincronia_test.dart`.

## Download pela API oficial

Além da pasta copiada à mão, o app baixa da API oficial. O endereço antigo
(`arquivos.louvorja.com.br`, gravado no banco de 2024) foi desativado; o atual é:

    GET https://api.louvorja.com.br/json_db/config       versão do acervo
    GET https://api.louvorja.com.br/json_db/music_{id}   música + letra + url_music
    GET https://api.louvorja.com.br/json_db/album_{id}   álbum + faixas
    GET https://api.louvorja.com.br/file{url_music}      o MP3

Os **ids de música são estáveis** desde 2024, então o catálogo local casa com a
API. Já o caminho do arquivo mudou (`musicas/…` virou `/musics/pt/…`, com
diferenças de maiúsculas nos acentos), por isso o app pergunta o `url_music` à
API em vez de derivá-lo do catálogo. O arquivo é gravado localmente no caminho
do catálogo, a mesma convenção da pasta copiada — a resolução de mídia não
precisa saber de onde veio.

O servidor ignora o cabeçalho `Range`: pedir um byte devolve o arquivo inteiro.
Por isso o teste de conexão usa `json_db/config`, de 115 bytes.

## Verificado no emulador

Android 36.1, x86_64:

- grade por categoria, com o ano como subtítulo;
- Hinário Adventista com busca por número — "43" leva a *Vem, Santo Espírito, Agora*;
- busca global: "santo" devolve 38 músicas, cada uma com seu álbum e duração;
- coletâneas on-line: playlists com miniaturas e reprodução do vídeo no app;
- download em lote: "Doxologia" estimou 48 faixas e 181 MB antes de iniciar;
- Bíblia nas 12 traduções;
- sincronização real com a API: *versão 184 → 184, 67 álbuns conferidos*;
- download de uma faixa e reprodução com letra sincronizada sobre a imagem de
  fundo, em maiúsculas — aos 31s o verso cujo tempo no catálogo é 31s.

## Pendente

- Licenças do Android SDK não aceitas (`flutter doctor --android-licenses`).
- O release ainda sai com a chave de debug do PC que compila, a menos que exista
  `android/key.properties` — ver [Chave de assinatura](#chave-de-assinatura).
- O catálogo embutido é de agosto de 2024 (a API está na versão 184, de julho de
  2026). Atualizá-lo exige regerar o banco a partir de uma instalação recente do
  programa, ou passar a consumir `json_db` direto.

## Dois apps: Louvor JA e Hinários

O mesmo código gera dois apps, que se instalam **lado a lado** (identificadores
diferentes, cada um com seus ajustes e downloads):

| Flavor | App | Identificador | Catálogo no APK |
|---|---|---|---|
| `louvorja` | **Louvor JA**, completo: 75 álbuns, Bíblia, coletâneas on-line | `br.com.wisejr.louvorja` | 27 MB |
| `hinario` | **Hinários**, só os dois hinários | `br.com.wisejr.louvorja.hinarios` | < 1 MB |

```bash
flutter run --flavor louvorja
flutter build apk --release --split-per-abi --flavor hinario
```

Com os flavors definidos, **todo comando de build ou `run` precisa do
`--flavor`**; sem ele o Gradle monta os dois e o Flutter não acha o APK. Os
testes não precisam (`flutter test` roda sem flavor).

O Hinários existe para quem tem pouco espaço no celular e não quer um acervo de
~15 GB. Não é o Louvor JA com abas escondidas:

- **O APK leva só o catálogo dos hinários** — 1.214 hinos, com letra, tempos e
  caminhos de áudio, em menos de 1 MB. O catálogo do Louvor JA, as capas e os
  fundos entram só no flavor `louvorja` (assets condicionais no
  `pubspec.yaml`). O código da Bíblia e das coletâneas sai no tree-shaking,
  porque `soHinarios` (`lib/app_atual.dart`) é constante de compilação.
- **Nada é baixado sem a pessoa tocar um hino.** Cada hino tocado ocupa ~3,5 MB
  (e o fundo dos slides, algumas centenas de KB). *Ajustes → Hinos baixados*
  mostra o total, e *Apagar hinos baixados* libera tudo: as letras continuam no
  app, e o áudio volta a ser baixado quando tocar.
- **Quem já tem os hinos no celular aponta para a pasta** (a do LouvorJA
  copiada do PC), como no Louvor JA: o app indexa e toca direto de lá, sem
  baixar nada, e diz quantos hinos e playbacks encontrou. A seção é o mesmo
  componente nos dois apps (`lib/telas/secao_pasta.dart`).
- **A tela inicial é a lista de hinos**, com a engrenagem dos Ajustes na barra
  de busca. Os Ajustes têm só a pasta, o espaço ocupado, "baixar um hinário
  inteiro" (opcional, com o tamanho antes de começar), atualização e créditos —
  nada de URL de servidor ou voz da Bíblia.
- **Sem sincronização com a API do acervo**, que traria os álbuns das
  coletâneas para dentro do catálogo.

O catálogo do Hinários sai do catálogo do Louvor JA:

```bash
python ferramentas/build_hinario.py
```

Rode sempre que regerar o `assets/louvorja_pt.db.gz`. A saída é determinística:
sem mudança no catálogo, o `assets/hinario.db.gz` sai idêntico.

## Atualização automática do app

O app se atualiza sozinho, no mesmo padrão do app de recadastramento: ninguém
precisa mandar APK por WhatsApp a cada versão.

1. **Ao abrir**, o app consulta o manifesto da última release:
   `https://github.com/Wiserjr/louvorja/releases/latest/download/atualizacao-{applicationId}.json`.
   Sem rede ou sem versão nova, nada aparece.
2. **Havendo versão nova**, oferece atualizar. Na primeira vez o Android pede
   para liberar a instalação por este app; o app abre a tela e, na volta,
   continua sozinho.
3. **Baixa o APK** da arquitetura do aparelho para o cache, com progresso e
   cancelamento, e confere que o arquivo é um APK legível, do mesmo app e da
   versão anunciada.
4. **Entrega ao instalador do sistema** (`PackageInstaller`), que mostra a
   confirmação. Se o app estiver em segundo plano quando o download termina,
   uma notificação traz a pessoa de volta.

*Ajustes → Procurar atualização* faz a mesma consulta na hora.

O manifesto é validado com o rigor do recadastramento, porque é por ele que um
APK entra no aparelho (`interpretarManifesto`, com testes em
`test/atualizacao_test.dart`): o `applicationId` tem de ser o do app — o Louvor
JA e o Hinários convivem e um não pode receber o APK do outro —, os links só
podem apontar para releases deste repositório, redirecionamentos só seguem para
os hosts do GitHub, e o `versionName` só aceita números e pontos, porque vai
direto para o diálogo.

**O que isso exige na publicação**, e o `publicar.ps1` já faz:

- compilar os dois apps e publicar um manifesto por app junto com os APKs;
- **subir o número depois do `+`** no `pubspec.yaml` a cada release — é ele que
  os apps comparam, e o script recusa publicar se ele não crescer;
- assinar sempre com a mesma chave (seção seguinte).

Com `--split-per-abi` o Flutter soma 1000 × a arquitetura ao versionCode (o
`+10` vira 2010 no arm64). Os apps comparam só a base, o resto da divisão por
1000, então ela precisa ficar abaixo de 1000.

## Chave de assinatura

A atualização só entra por cima se o APK novo for assinado com **a mesma chave**
do instalado. Com chave diferente o Android recusa, e a única saída é
desinstalar — o que apaga as músicas baixadas pelo app.

Sem `android/key.properties`, o release sai com a chave de debug do PC que
compila (`%USERPROFILE%\.android\debug.keystore`). É assim que as releases até
aqui foram assinadas, e funciona **enquanto se publicar sempre do mesmo PC**:
formatar o PC ou publicar de outro gera outra chave e quebra a atualização de
todo mundo. Para fixar a chave, crie `android/key.properties` (ele e os
`.keystore`/`.jks` já estão no `.gitignore`):

```properties
storeFile=C:/Users/SEU_USUARIO/.android/debug.keystore
storePassword=android
keyAlias=androiddebugkey
keyPassword=android
```

Apontar para o próprio `debug.keystore` mantém as instalações atuais
recebendo atualização. Guarde uma cópia dele fora do PC: perdê-lo significa que
ninguém recebe mais atualização sem reinstalar. A alternativa — uma chave de
release nova, com `keytool -genkeypair` — é o caminho "de manual", mas exige
que todos reinstalem uma vez.

Um APK compilado em outra máquina (como os de teste) tem outra chave: ele
instala, mas as atualizações oficiais não entram por cima dele.

## Publicar e compartilhar

O repositório é privado. Para enviar ao GitHub e criar a release com os APKs:

```bash
# uma vez, no seu terminal (abre o navegador)
"/c/Program Files/GitHub CLI/gh.exe" auth login

# depois, na raiz do projeto
powershell -ExecutionPolicy Bypass -File publicar.ps1
```

### Dois apps, dois ciclos

O mesmo código gera dois apps (`productFlavors` no `build.gradle.kts`), e cada
um tem a sua versão e a sua release:

| App | Versão em | Tag | Notas |
|---|---|---|---|
| Louvor JA | `pubspec.yaml` | `v1.0.12` | `.github/RELEASE_NOTES.md` |
| Hinários | `versoes.json` | `hinarios-v1.0.11` | `.github/RELEASE_NOTES_HINARIOS.md` |

O `publicar.ps1` compila e publica **só os apps cujo número subiu** — o
Hinários muda poucas vezes por ano e não precisa de release a cada avanço do
Louvor JA.

Os manifestos da atualização automática ficam numa release de tag fixa,
`atualizacao`, fora do ciclo de versão. Antes eles iam em `releases/latest`, o
que prendia os dois apps ao mesmo ciclo: só uma release pode ser a mais
recente, então publicar um obrigava a republicar o outro.

O `versionCode` de cada app **nunca pode diminuir nem repetir** — é o número
que o app instalado compara. Por isso o Hinários começou em 12, onde a 1.0.11
o deixou: reiniciar em 1 deixaria todo mundo sem receber atualização.

O script roda `flutter analyze`, os testes e a conferência do catálogo, compila
os três APKs por arquitetura, envia os commits e publica a release. A **tag vem do `version:` do
pubspec.yaml** — para lançar a 1.0.4, suba a versão lá e rode o script. Se a tag
já existir, ele substitui os APKs e as notas em vez de criar outra release.

Duas opções para os casos em que o ciclo completo não faz sentido:

```bash
# republicar os APKs que já estão em build\, sem recompilar
powershell -ExecutionPolicy Bypass -File publicar.ps1 -SemCompilar

# pular analyze e testes
powershell -ExecutionPolicy Bypass -File publicar.ps1 -SemTestes
```

O repositório é público, então o link da release baixa direto, sem login.

Para distribuir a um grupo maior, é mais simples enviar o APK direto (WhatsApp,
Drive) do que abrir o repositório.

## Áudio bíblico gravado (Bible Brain)

Gravações narradas por pessoas, da **Bible Brain** (Faith Comes By Hearing) —
gratuita para uso não comercial. Configure em *Ajustes → Bíblia em áudio*:

1. Peça sua chave em <https://4.dbt.io/api_key/request>
2. Cole no campo e toque em **Verificar e listar versões**
3. Escolha a versão; o botão de ouvir na Bíblia passa a tocar a gravação

Não é possível embutir as gravações do YouVersion/bible.com nem de apps
semelhantes: são obras licenciadas de editoras, e os termos vedam extração e
redistribuição. A chave por usuário é justamente o que separa uso legítimo de
cópia.

Contrato usado (do OpenAPI oficial em `4.dbt.io/open-api-4.json`):

    GET /bibles?language_code=por&media=audio&v=4&key=…    lista as versões
    GET /bibles/filesets/{fileset_id}/{livro}/{cap}?v=4…   devolve data[].path

O `fileset_id` — e não o id da Bíblia — é o que o endpoint de capítulo recebe. A
API identifica livros por código USFM (`GEN`, `PSA`, `MAT`); o catálogo daqui usa
número de 1 a 66, e a conversão entre os dois tem testes próprios, porque um
deslocamento de uma posição tocaria o livro errado sem quebrar nada visivelmente.

Quando não há chave, versão escolhida, ou quando a versão não cobre o capítulo
aberto — uma edição só do Novo Testamento, por exemplo —, o app volta sozinho
para a voz sintetizada.

## Licenciamento

Os MP3, as capas e as traduções bíblicas são de terceiros, e o catálogo deriva do
acervo de louvorja.com.br. Uso pessoal ou na igreja local é uma coisa; distribuir
um APK com esse conteúdo é outra, e aí vale conversar com o autor do LouvorJA.

A exceção é a **Bíblia Livre (BLIVRE)**, incluída em 2026: está sob Creative
Commons Atribuição 3.0 Brasil, de Diego Santos, Mário Sérgio e Marco Teles, e
pode ser redistribuída livremente desde que creditada — o crédito por extenso
está em *Ajustes → Créditos*, e os autores aceitam a sigla sozinha onde falta
espaço, como num slide ou num cartão. Entra em duas edições: `BLIVRE`, do texto crítico Nestle 1904, e `BLIVRE-TR`,
do Textus Receptus — a diferença aparece em passagens como 1João 5:7. São as
duas únicas das doze que o app pode distribuir sem negociar com editora.

Vale registrar o que não existe: as versões da Sociedade Bíblica do Brasil (ARA,
ARC, NTLH, NAA), da Trinitariana (ACF, ACRF) e da Mundo Cristão (NVT) não são
licenciáveis pela plataforma da YouVersion — essas editoras não são parceiras do
programa Fast-track. Regularizá-las passa por negociação direta com cada uma.
