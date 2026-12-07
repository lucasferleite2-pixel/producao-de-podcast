# Distribuição — ID3, hosting, RSS, Spotify e Apple Podcasts

Módulo 9 do curso (aulas 27–33).

## Por que distribuir

Tornar o podcast acessível → atingir e informar o público → aumentar
a audiência e as possibilidades de investimento que tornam o podcast
lucrativo.

## 1. ID3 tagging (metadados do MP3)

Depois de exportado, o MP3 não tem título, artista, álbum, data nem
capa — é preciso adicionar:

- **Via iTunes (gratuito):** arraste o MP3, botão direito → Get Info →
  Options → tipo de mídia **Podcast**; preencha título, artista
  (ex.: "Filmicom Podcast"), data (ex.: 26/04/2019), ano e **capa**
  (Add Artwork). *(Hoje o app é o Música/Apple Music; o princípio é o
  mesmo.)*
- **Via Audition:** mude o painel para Radio Production (ou Window →
  Metadata), arraste o MP3 (**só funciona com MP3, não com WAV**),
  dois cliques no arquivo para habilitar a foto, preencha título,
  artista, álbum, data e capa, File → Save. Se a sua DAW não tem o
  recurso, use o iTunes (ou outro tagueador).

Sem ID3, o episódio chega às plataformas sem identificação — e o
hosting pré-preenche os campos a partir dele no upload.

## 2. Media hosting (onde o podcast mora)

**Hosting ≠ plataforma.** Spotify e Apple Podcasts são plataformas
(onde se ouve); o hosting é o provedor onde o arquivo fica armazenado
e de onde sai o RSS feed. Sem hosting (e sem RSS), não se entra nas
plataformas — diferente do YouTube, onde se sobe o vídeo direto.

O que o hosting entrega: armazenamento, **geração do RSS feed**,
estatísticas (ouvintes, horário de pico, localização), agendamento de
publicações e tags (palavras-chave para busca). Dá para hospedar no
próprio site, mas aí é preciso programar o XML do RSS à mão.

| Hosting | Característica |
|---|---|
| **SoundCloud** | Gratuito até **3h** de upload; bom para experimentar. Acima disso, plano pago. |
| **Libsyn** | Um dos mais usados no mundo; ID3, estatísticas, agendamento — bem automático (cadastro uma vez, depois só a descrição do episódio). |
| **Blubrry** | Semelhante ao Libsyn; integra com WordPress. |

Escolha pelo bolso e pelas ferramentas. O curso demonstra com o
SoundCloud (gratuito) e indica Libsyn como o mais usado.

## 3. RSS feed

O RSS é um formato XML de distribuição: ele agrega o episódio, os
metadados (ID3), a capa e o arquivo de áudio num link só. As
plataformas **leem o feed** — em nenhum momento se escreve descrição
dentro do Spotify ou da Apple; tudo o que aparece lá veio do RSS.

O hosting gera o feed a partir do que você preencheu (título, resumo
do episódio, imagem, arquivo). Copie o link do feed e use-o nas
submissões.

## 4. SoundCloud — upload e RSS (demonstração)

1. soundcloud.com/for/podcasting → Upload for Free (ou conheça os
   planos). Entre com a conta Google, vá em Profile → Upload.
2. **Público**, escolha o arquivo. Enquanto carrega, preencha: título,
   artista e álbum e capa já vieram do ID3; gênero → Custom → "Podcast";
   **tags** (ex.: filmicom, áudio, vídeo, microfones, gravadores);
   descrição do episódio; privacidade pública.
3. Em **Permissions**, habilite o **RSS Feed** e, se quiser permitir
   download direto, **Enable Direct Downloads**. Salve.
4. Copie o RSS: três pontinhos → Settings → Content → campo RSS Feed.
   Use-o no Spotify e na Apple.

## 5. Validar o RSS — Podbase

Antes de submeter, valide o feed em **podb.se/validate**: cole o RSS
e dê Go. Ele verifica o XML e os campos. Aviso de Cover Art por
resolução um pouco acima não é problema; categorias que o iTunes tem
e o Spotify não tem podem pedir ajuste — para o Spotify, estando
correto, pode prosseguir.

## 6. Spotify for Podcasters

1. **podcasters.spotify.com** → Login (crie a conta se não tiver) →
   Get Started.
2. Cole o RSS Feed — ele já traz nome e foto. Next.
3. Hosting Provider: SoundCloud não aparece na lista — deixe **Other**.
   Categoria: **Arte e Entretenimento**. Next, confira e **Submit**.
4. Na demonstração, o podcast estava no ar em poucas horas. (O
   episódio de teste foi removido depois — o oficial é o da Filmicom.)

## 7. Apple Podcasts (iTunes, no curso)

Mais exigente que o Spotify. Dois problemas apareceram na demonstração
e como foram resolvidos:

1. **Categoria:** o validador pedia uma categoria. No SoundCloud →
   Settings → Content → categoria: adicione **TV e Filme**, idioma
   **Português**. Salve.
2. **Capa:** 1400×1400 **não é aceita**. Refaça a arte em
   **2000×2000 px** (no exemplo, no Photoshop: Imagem → Tamanho da
   imagem → 2000×2000, Save As JPEG), suba no SoundCloud (Update
   Image) e salve.
3. **"Include in RSS Feed":** marcado, todo novo upload entra no RSS
   sozinho — e as plataformas atualizam junto.
4. Depois de alterar a capa, **copie novamente o RSS atualizado**
   (Settings → Content).
5. **iTunes Connect** (hoje **Apple Podcasts Connect**):
   itunesconnect.apple.com → login (gratuito) → Podcasts → cole o RSS
   → **Validate** (status: pronto para submeter; mostra descrição,
   título e o que veio do SoundCloud) → **Submit**. Em algumas horas,
   o podcast está no ar.

**Resumo da distribuição:** ID3 → hosting → RSS → validar no Podbase
→ Spotify for Podcasters → Apple Podcasts Connect. O feed é a fonte
única de verdade: qualquer mudança (capa, categoria, descrição) se faz
no hosting e se reflete nas plataformas.
