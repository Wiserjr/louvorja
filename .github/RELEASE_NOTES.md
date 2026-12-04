Dois apps Android com o acervo do LouvorJA, que podem ser instalados lado a
lado:

- **Louvor JA** — álbuns, hinários, letra sincronizada, Bíblia e as coletâneas
  on-line.
- **Hinários** — só o Hinário Adventista e o de 1996, para quem tem pouco
  espaço no celular: o APK tem ~20 MB e nada é baixado sem você tocar um hino.

## Instalação

Baixe o APK da arquitetura do seu aparelho e abra o arquivo no celular. Será
preciso permitir a instalação de "fontes desconhecidas" para este app.

São dois apps, que podem ser instalados lado a lado:

| Arquivo | App | Para |
|---|---|---|
| `louvorja-arm64-v8a.apk` | Louvor JA | praticamente todo celular atual |
| `louvorja-armeabi-v7a.apk` | Louvor JA | aparelhos antigos, 32 bits |
| `hinarios-arm64-v8a.apk` | Hinários | praticamente todo celular atual |
| `hinarios-armeabi-v7a.apk` | Hinários | aparelhos antigos, 32 bits |
| `*-x86_64.apk` | — | emuladores |

Na dúvida, use o **arm64-v8a**.

## Atualização automática

A partir desta versão o app **se atualiza sozinho**: ao abrir, ele confere se
há versão nova e oferece baixar. A instalação sempre pede a sua confirmação e
entra por cima da atual, sem perder as músicas baixadas. Também dá para
procurar na hora em *Ajustes → Procurar atualização*.

Na primeira vez o Android pede para liberar a instalação de apps por este
aplicativo; o próprio app abre a tela certa.

## Para quem tem dificuldade de ler

- **Ouvir a Bíblia**: o capítulo é lido em voz alta, com o versículo atual
  destacado e velocidade ajustável. Funciona nas doze traduções. Precisa da voz
  em português instalada no aparelho (Configurações → Idiomas → Conversão de
  texto em voz).
- **Letra maior**: botões A− e A+ no topo do leitor.

## Se você já tem o app instalado, leia isto

**As versões 1.0.0 a 1.0.3 não conseguiam se atualizar entre si.** Por um
descuido nosso, todas foram publicadas com o mesmo número interno de versão
(`versionCode`), e o Android se recusa a instalar por cima um APK cujo número
interno não é maior que o já instalado. Na prática: quem instalou a 1.0.0
continuou nela, mesmo baixando as seguintes — a instalação falhava, ou o
sistema a ignorava em silêncio.

A partir da **1.0.4** isso está corrigido, e as próximas atualizações vão
instalar normalmente. Só que esta ainda precisa de um empurrão:

> Se aparecer erro ao instalar por cima, **desinstale o app antigo** e instale
> este APK. Suas configurações se perdem (pasta das músicas, voz da leitura),
> mas as músicas já baixadas ficam no aparelho.

Para conferir se deu certo: *Ajustes → Sobre → Versão do app*, que a partir
desta versão mostra `1.0.5` e, entre parênteses, o número interno que o
Android usa para decidir se aceita a atualização. Ele **muda conforme a
arquitetura** — `1006` no armeabi-v7a, `2006` no arm64-v8a, `4006` no
x86_64 — e é normal que seja assim; o que importa é ele crescer a cada
versão.

Não confunda com o **Versão do acervo**, na mesma tela: aquele é o catálogo
de músicas, não o aplicativo.

## Nesta versão

- **Fundo dos slides mais firme.** Em algumas músicas — como as de "Chegou a
  Hora" — a arte não aparecia e a música tocava toda com o fundo cinza. Quando a
  imagem precisava vir do servidor, o app a pedia dezenas de vezes ao mesmo
  tempo e guardava o primeiro erro como resposta definitiva. Agora ele pede uma
  vez e, se falhar, tenta de novo sozinho.
- **A arte aparece inteira.** No celular em pé, o fundo era cortado a menos da
  metade da largura, e logotipos nos cantos ficavam de fora. Agora a imagem
  aparece por inteiro, sobre uma cópia desfocada dela mesma que preenche as
  faixas. Em tela larga fica igual.
- **O Hinários agora tem repositório próprio**, com o seu próprio link de
  download: github.com/Wiserjr/hinarios. O Louvor JA continua aqui.

## Da versão anterior

- **Álbuns novos baixam de novo.** Faixas que chegaram pela sincronização com o
  servidor (como o CD "Somos a Igreja") falhavam no download com "HTTP 404": o
  servidor passou a informar o endereço completo do arquivo, e o app o tratava
  como se fosse só o caminho. Corrigido, e as faixas e capas já gravadas errado
  são consertadas sozinhas na primeira abertura — não precisa sincronizar de
  novo nem reinstalar.
- **"Calculando o que falta" não demora mais.** Para decidir o que baixar, o app
  consultava a pasta de músicas arquivo por arquivo, e num lote grande (os dois
  hinários, cantado e playback) isso levava minutos. Agora ele lê cada pasta uma
  vez só.

## Da versão anterior

- **Atualização automática mais estável.** O app passou a consultar um endereço
  fixo em vez da última release publicada. Na prática: o Louvor JA e o app
  Hinários agora se atualizam de forma independente — você deixa de receber
  aviso de versão nova de um por causa de mudança no outro.

## Da versão anterior

- **Acervo atualizado para a versão 186**, com 167 vídeos novos do Novo
  Hinário Adventista (hinos 228 em diante), as playlists de 201 a 600 e os
  canais reorganizados.
- **Músicas em Opus.** O acervo foi reencodificado e os arquivos ficaram cerca
  de um terço menores. Se você copiou a pasta do PC antes disso, **não precisa
  recopiar nada**: o app encontra os MP3 que já estão no seu aparelho. O que
  for baixado daqui em diante vem no formato novo.

## Da versão anterior

- **Atualização automática.** Esta é a última versão que você instala à mão:
  daqui em diante o app avisa quando houver versão nova, baixa e pede a sua
  confirmação para instalar. Também em *Ajustes → Procurar atualização*.
- **App Hinários**, novo: só os dois hinários, com busca por número ou nome,
  e para cada hino as opções do site app.louvorja.com.br — Cantado, Playback,
  Sem áudio (slides passados à mão) e Letra. Quem já tem os hinos no celular
  aponta a pasta em *Ajustes → Hinos que você já tem* e não baixa nada.
- **Aba Hinários no Louvor JA**, a primeira, com as mesmas opções.
- **Sem áudio e Letra** no player: passe os slides à mão, ou leia o hino
  inteiro em estrofes, com letra maior.
- **Baixar em lote também o playback**, em *Ajustes → Baixar músicas*.
- **Correção**: depois de apagar as músicas baixadas, o app tentava tocar os
  arquivos apagados.

## Da versão anterior

- **Controles de reprodução.** Ao abrir uma música por dentro de um álbum, o
  player agora percorre o álbum inteiro: botões de faixa anterior e próxima,
  modo **aleatório** e **repetição** (a fila toda ou só a faixa atual). Ao
  terminar, ele avança sozinho conforme o modo escolhido. Pela busca global, a
  fila é o resultado da busca.

## Da versão anterior

- **Baixar os fundos dos slides de uma vez.** Em *Ajustes → Fundos dos slides*
  o app mostra quantas das 1.003 imagens faltam no aparelho e baixa todas num
  pacote único. Antes elas vinham do servidor uma a uma durante a reprodução,
  o que exigia internet no meio do culto — e quem instalou o APK sem ter o
  programa no computador não tinha como obtê-las.

## Da versão anterior

- **Fundo dos slides não pisca mais.** Quando um slide entrava e sua imagem
  ainda não tinha sido lida, a tela mostrava um retângulo liso até carregar —
  e, se a imagem não estivesse na pasta copiada, o liso ficava enquanto o app
  a buscava no servidor. Durante o culto isso parecia que o slide travava.
  Agora as imagens da música são carregadas assim que ela abre, e o fundo
  anterior permanece na tela enquanto o próximo chega.
- **Acervo atualizado para a versão 185.**

## Novidades desde a 1.0.0

Se você ficou preso numa versão antiga, é isto que chega de uma vez:

- **Versículo do dia** no topo da aba Bíblia. Um toque abre o capítulo no
  leitor; o ícone leva ao cartão de imagem. Funciona sem internet, em qualquer
  das doze traduções.
- **Bíblia Livre (BLIVRE)** em duas edições: `BLIVRE`, do texto crítico Nestle
  1904, e `BLIVRE-TR`, do Textus Receptus. É a única tradução do app com
  licença livre — Creative Commons Atribuição 3.0 Brasil.
- **Ouvir a Bíblia** com escolha de motor e voz, e **Bíblia em áudio** pela
  Bible Brain quando há chave configurada.
- **Download de músicas pelo app**, por álbum, categoria ou acervo inteiro.
- **Versão do app visível** em *Ajustes → Sobre*, para você saber se está em dia.

## Compartilhar

- **Versículo como imagem**: cartão quadrado sobre uma foto escolhida pelo tema
  do texto — um toque troca a imagem.
- **Como texto**: versículo, passagem, título da música ou a letra completa.

## O que vem dentro

- 75 álbuns em 9 categorias, com o ano no subtítulo
- Hinário Adventista (601 hinos) e o de 1996 (613), com busca por número
- 59.520 linhas de letra com tempo, sincronizadas com o áudio
- Bíblia completa em 12 traduções (373.249 versículos)
- Coletâneas on-line: 5 canais, 16 playlists, 1.150 vídeos
- Busca no texto bíblico e busca global por álbuns e músicas

O catálogo inteiro cabe no APK. O áudio, não: são quase 14 GB.

## Como colocar as músicas

Duas formas, combináveis:

1. **Copiar a pasta** — no computador, `python ferramentas/empacotar.py --listar`
   mostra os álbuns; escolha os que quiser, gere a pasta e copie para o celular.
   Depois aponte o app para ela em *Ajustes → Pasta das músicas*.
2. **Baixar pelo app** — *Ajustes → Baixar músicas* permite baixar um álbum, uma
   categoria inteira ou todo o acervo, com estimativa de tamanho antes.

## Observações

- O app se mantém em dia com a API oficial: em *Ajustes → Versão do acervo* ele
  compara com o servidor e traz o que houver de novo.
- Esta versão é assinada com chave de depuração, adequada para instalação
  direta, não para publicação em loja.
- Músicas, capas e traduções bíblicas são de seus respectivos detentores; o
  acervo deriva de louvorja.com.br. A exceção é a **Bíblia Livre**, sob
  Creative Commons Atribuição 3.0 Brasil — crédito em *Ajustes → Créditos*.
